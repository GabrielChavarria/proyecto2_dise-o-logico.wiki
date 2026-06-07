<html>
<body>
<!--StartFragment--><html><head></head><body><h1><code>divisor_enteros</code></h1>
<h2>1. Función del módulo</h2>
<p>Realiza la <strong>división entera sin signo</strong> de dos operandos mediante el algoritmo iterativo de desplazamiento y resta (Harris &amp; Harris §5.7.2), implementado como un <strong>pipeline de N+1 etapas</strong>. Para cada par <code>(dividendo, divisor_b)</code> marcado con <code>valid</code>, el módulo entrega el <code>cociente</code> y el <code>residuo</code> exactos <strong>N+1 ciclos</strong> después, indicados por la señal <code>done</code>.</p>
<hr>
<h2>2. Descripción de funcionamiento</h2>
<p>El módulo opera como un pipeline lineal de N etapas de cómputo precedidas por un registro de entrada (etapa 0). En cada etapa <em>i</em>, el residuo parcial se desplaza una posición a la izquierda, se inserta el bit correspondiente del dividendo y se realiza una resta tentativa con el divisor:</p>
<pre><code>r_shift = { r_pipe[i][M-2:0], a_pipe[i][N-1-i] }   // desplaza e inserta el bit actual
sub     = {1'b0, r_shift} - {1'b0, b_pipe[i]}        // resta tentativa
q_bit   = ~sub[M]                                     // 1 si R &gt;= B (sin borrow)
r_next  = q_bit ? sub[M-1:0] : r_shift               // conserva el residuo correcto
</code></pre>
<p>Los N bits del cociente se construyen de forma progresiva: cada etapa concatena <code>q_bit</code> al registro acumulado, de modo que el resultado queda en orden correcto al llegar a la etapa final.</p>

Condición | Comportamiento
-- | --
rst_n = 0 | Todos los registros del pipeline se fuerzan a 0
valid = 1 | Etapa 0 captura dividendo y divisor_b; la burbuja válida inicia su recorrido
valid = 0 | Etapa 0 registra ceros; la burbuja inválida se propaga sin alterar la salida actual
done = 1 | cociente y residuo son válidos en la salida


<hr>
<h2>5. Testbench</h2>
<p>El testbench <code>tb_divisor_enteros.sv</code> verifica el funcionamiento del módulo con los parámetros por defecto (<code>N=6</code>, <code>M=4</code>). La latencia esperada en todos los casos es <strong>N+1 = 7 ciclos</strong> entre la activación de <code>valid</code> y la de <code>done</code>.</p>
<h3>Casos de prueba</h3>
<ol>
<li>
<p><strong>Inicialización y reset</strong></p>
<ul>
<li>Se aplica reset al sistema.</li>
<li>Se verifica que <code>cociente</code>, <code>residuo</code> y <code>done</code> inicien en cero.</li>
</ul>
</li>
<li>
<p><strong>División exacta (residuo = 0)</strong></p>
<ul>
<li><code>6 ÷ 2</code> → cociente = 3, residuo = 0</li>
<li><code>15 ÷ 5</code> → cociente = 3, residuo = 0</li>
</ul>
</li>
<li>
<p><strong>División con residuo no nulo</strong></p>
<ul>
<li><code>7 ÷ 3</code> → cociente = 2, residuo = 1</li>
<li><code>63 ÷ 15</code> → cociente = 4, residuo = 3 <em>(valores máximos para N=6, M=4)</em></li>
</ul>
</li>
<li>
<p><strong>Dividendo menor que el divisor</strong></p>
<ul>
<li><code>3 ÷ 7</code> → cociente = 0, residuo = 3</li>
<li>Verifica que el algoritmo no produzca desbordamiento en la resta.</li>
</ul>
</li>
<li>
<p><strong>División por uno</strong></p>
<ul>
<li><code>42 ÷ 1</code> → cociente = 42, residuo = 0</li>
</ul>
</li>
<li>
<p><strong>Dividendo igual a cero</strong></p>
<ul>
<li><code>0 ÷ 5</code> → cociente = 0, residuo = 0</li>
</ul>
</li>
<li>
<p><strong>Verificación de <code>valid</code> inactivo</strong></p>
<ul>
<li>Se presentan operandos sin activar <code>valid</code>.</li>
<li>Se comprueba que <code>done</code> no se eleve y no se genere ningún resultado espurio.</li>
</ul>
</li>
<li>
<p><strong>Throughput del pipeline</strong></p>
<ul>
<li>Se envían múltiples operaciones consecutivas con <code>valid</code> activo en ciclos sucesivos.</li>
<li>Se verifica que los resultados aparezcan en orden, un resultado por ciclo, tras la latencia inicial de N+1 ciclos.</li>
</ul>
</li>
<li>
<p><strong>Reset asíncrono durante operación</strong></p>
<ul>
<li>Se lanza una operación y se aplica reset a mitad del pipeline.</li>
<li>Se verifica que todos los registros del pipeline limpien su contenido de inmediato.</li>
</ul>
</li>
</ol>
<h3>Resultado</h3>
<p><em>(Imagen de simulación pendiente)</em></p>
<hr>
<h2>6. Consideraciones de diseño</h2>
<ul>
<li>El módulo es <strong>completamente sincrónico</strong>; todos los registros se actualizan en el flanco positivo de <code>clk</code>.</li>
<li>El reset es <strong>asíncrono activo en bajo</strong>: limpia todos los registros del pipeline de forma inmediata, independientemente del estado del reloj.</li>
<li>La señal <code>valid</code> debe activarse <strong>exactamente un ciclo</strong> para capturar un par de operandos. Si permanece alta varios ciclos, se generan múltiples burbujas válidas superpuestas en el pipeline.</li>
<li>La latencia de <strong>N+1 ciclos</strong> incluye el registro de entrada (etapa 0) más N etapas de cómputo. Con los parámetros por defecto (<code>N=6</code>), el resultado aparece 7 ciclos después de <code>valid</code>.</li>
<li>El throughput máximo es de <strong>un resultado por ciclo</strong> cuando <code>valid</code> se activa en ciclos consecutivos, una vez superada la latencia inicial.</li>
<li>El módulo <strong>no detecta división por cero</strong>: con <code>divisor_b = 0</code>, todos los <code>q_bit</code> resultan en 1, produciendo <code>cociente = 2ᴺ−1</code> y un residuo indeterminado.</li>
<li>El divisor y el dividendo se propagan a través de todas las etapas del pipeline (<code>b_pipe</code>, <code>a_pipe</code>), lo que incrementa el área de hardware pero elimina la necesidad de registros globales compartidos.</li>
<li>Los parámetros <code>N</code> y <code>M</code> son independientes. Se recomienda <code>M ≤ N</code> para garantizar que el residuo resultante sea siempre menor que el divisor.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>