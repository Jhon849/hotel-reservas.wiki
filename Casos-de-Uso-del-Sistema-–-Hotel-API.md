<html>
<body>
<!--StartFragment--><h1 data-start="410" data-end="451">🧩 Casos de Uso del Sistema – Hotel API</h1>
<p data-start="453" data-end="602">Los <strong data-start="457" data-end="473">casos de uso</strong> describen cómo interactúan los actores con el sistema para lograr un objetivo dentro del proceso de reservas y gestión hotelera.</p>
<hr data-start="604" data-end="607">
<h2 data-start="609" data-end="639">👥 1. Actores Identificados</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Actor | Rol en el sistema
-- | --
🧑‍💼 Cliente | Consulta disponibilidad, realiza reservas y paga
🛎️ Recepcionista | Gestiona check-in y check-out
🧑‍🔧 Administrador | Configura habitaciones, tarifas y disponibilidad
💳 Pasarela de Pago | Procesa transacciones de pago

</div></div>
<hr data-start="1162" data-end="1165">
<h2 data-start="1167" data-end="1197">📄 2. Lista de Casos de Uso</h2>
<ul data-start="1199" data-end="1563">
<li data-start="1199" data-end="1236">
<p data-start="1201" data-end="1236"><strong data-start="1201" data-end="1236">CU01 – Consultar disponibilidad</strong></p>
</li>
<li data-start="1237" data-end="1263">
<p data-start="1239" data-end="1263"><strong data-start="1239" data-end="1263">CU02 – Crear reserva</strong></p>
</li>
<li data-start="1264" data-end="1292">
<p data-start="1266" data-end="1292"><strong data-start="1266" data-end="1292">CU03 – Listar reservas</strong></p>
</li>
<li data-start="1293" data-end="1330">
<p data-start="1295" data-end="1330"><strong data-start="1295" data-end="1330">CU04 – Consultar reserva por ID</strong></p>
</li>
<li data-start="1331" data-end="1362">
<p data-start="1333" data-end="1362"><strong data-start="1333" data-end="1362">CU05 – Registrar check-in</strong></p>
</li>
<li data-start="1363" data-end="1395">
<p data-start="1365" data-end="1395"><strong data-start="1365" data-end="1395">CU06 – Registrar check-out</strong></p>
</li>
<li data-start="1396" data-end="1425">
<p data-start="1398" data-end="1425"><strong data-start="1398" data-end="1425">CU07 – Crear habitación</strong></p>
</li>
<li data-start="1426" data-end="1456">
<p data-start="1428" data-end="1456"><strong data-start="1428" data-end="1456">CU08 – Editar habitación</strong></p>
</li>
<li data-start="1457" data-end="1489">
<p data-start="1459" data-end="1489"><strong data-start="1459" data-end="1489">CU09 – Eliminar habitación</strong></p>
</li>
<li data-start="1490" data-end="1522">
<p data-start="1492" data-end="1522"><strong data-start="1492" data-end="1522">CU10 – Listar habitaciones</strong></p>
</li>
<li data-start="1523" data-end="1563">
<p data-start="1525" data-end="1563"><strong data-start="1525" data-end="1563">CU11 – Consultar habitación por ID</strong></p>
</li>
</ul>
<hr data-start="1565" data-end="1568">
<h1 data-start="1570" data-end="1615">📝 3. Descripción Detallada de Casos de Uso</h1>
<hr data-start="1617" data-end="1620">
<h2 data-start="1622" data-end="1659">🔵 CU01 – Consultar Disponibilidad</h2>
<p data-start="1661" data-end="1792"><strong data-start="1661" data-end="1681">Actor principal:</strong> Cliente<br data-start="1689" data-end="1692">
<strong data-start="1692" data-end="1708">Descripción:</strong><br data-start="1708" data-end="1711">
Permite al cliente consultar qué habitaciones están disponibles entre dos fechas.</p>
<p data-start="1794" data-end="1815"><strong data-start="1794" data-end="1813">Precondiciones:</strong></p>
<ul data-start="1816" data-end="1847">
<li data-start="1816" data-end="1847">
<p data-start="1818" data-end="1847">El cliente accede al sistema.</p>
</li>
</ul>
<p data-start="1849" data-end="1871"><strong data-start="1849" data-end="1869">Postcondiciones:</strong></p>
<ul data-start="1872" data-end="1915">
<li data-start="1872" data-end="1915">
<p data-start="1874" data-end="1915">Se muestran las habitaciones disponibles.</p>
</li>
</ul>
<p data-start="1917" data-end="1939"><strong data-start="1917" data-end="1937">Flujo principal:</strong></p>
<ol data-start="1940" data-end="2170">
<li data-start="1940" data-end="1990">
<p data-start="1943" data-end="1990">El cliente ingresa fecha de entrada y salida.</p>
</li>
<li data-start="1991" data-end="2025">
<p data-start="1994" data-end="2025">El sistema valida las fechas.</p>
</li>
<li data-start="2026" data-end="2068">
<p data-start="2029" data-end="2068">El sistema consulta las habitaciones.</p>
</li>
<li data-start="2069" data-end="2118">
<p data-start="2072" data-end="2118">El sistema filtra según reservas existentes.</p>
</li>
<li data-start="2119" data-end="2170">
<p data-start="2122" data-end="2170">El sistema muestra las habitaciones disponibles.</p>
</li>
</ol>
<hr data-start="2172" data-end="2175">
<h2 data-start="2177" data-end="2203">🔵 CU02 – Crear Reserva</h2>
<p data-start="2205" data-end="2327"><strong data-start="2205" data-end="2225">Actor principal:</strong> Cliente<br data-start="2233" data-end="2236">
<strong data-start="2236" data-end="2252">Descripción:</strong><br data-start="2252" data-end="2255">
El cliente registra una reserva seleccionando una habitación disponible.</p>
<p data-start="2329" data-end="2350"><strong data-start="2329" data-end="2348">Precondiciones:</strong></p>
<ul data-start="2351" data-end="2398">
<li data-start="2351" data-end="2398">
<p data-start="2353" data-end="2398">La disponibilidad fue consultada previamente.</p>
</li>
</ul>
<p data-start="2400" data-end="2422"><strong data-start="2400" data-end="2420">Postcondiciones:</strong></p>
<ul data-start="2423" data-end="2478">
<li data-start="2423" data-end="2478">
<p data-start="2425" data-end="2478">La reserva queda registrada con estado <strong data-start="2464" data-end="2477">pendiente</strong>.</p>
</li>
</ul>
<p data-start="2480" data-end="2502"><strong data-start="2480" data-end="2500">Flujo principal:</strong></p>
<ol data-start="2503" data-end="2692">
<li data-start="2503" data-end="2552">
<p data-start="2506" data-end="2552">El cliente selecciona el tipo de habitación.</p>
</li>
<li data-start="2553" data-end="2581">
<p data-start="2556" data-end="2581">Ingresa datos y fechas.</p>
</li>
<li data-start="2582" data-end="2620">
<p data-start="2585" data-end="2620">El sistema valida disponibilidad.</p>
</li>
<li data-start="2621" data-end="2657">
<p data-start="2624" data-end="2657">El sistema almacena la reserva.</p>
</li>
<li data-start="2658" data-end="2692">
<p data-start="2661" data-end="2692">Se muestra el ID de la reserva.</p>
</li>
</ol>
<hr data-start="2694" data-end="2697">
<h2 data-start="2699" data-end="2727">🔵 CU03 – Listar Reservas</h2>
<p data-start="2729" data-end="2823"><strong data-start="2729" data-end="2749">Actor principal:</strong> Recepcionista<br data-start="2763" data-end="2766">
<strong data-start="2766" data-end="2782">Descripción:</strong><br data-start="2782" data-end="2785">
Permite visualizar todas las reservas.</p>
<p data-start="2825" data-end="2846"><strong data-start="2825" data-end="2844">Precondiciones:</strong></p>
<ul data-start="2847" data-end="2873">
<li data-start="2847" data-end="2873">
<p data-start="2849" data-end="2873">Haberse creado reservas.</p>
</li>
</ul>
<p data-start="2875" data-end="2897"><strong data-start="2875" data-end="2895">Postcondiciones:</strong></p>
<ul data-start="2898" data-end="2926">
<li data-start="2898" data-end="2926">
<p data-start="2900" data-end="2926">Se muestra lista completa.</p>
</li>
</ul>
<p data-start="2928" data-end="2950"><strong data-start="2928" data-end="2948">Flujo principal:</strong></p>
<ol data-start="2951" data-end="3075">
<li data-start="2951" data-end="2995">
<p data-start="2954" data-end="2995">El recepcionista solicita ver reservas.</p>
</li>
<li data-start="2996" data-end="3051">
<p data-start="2999" data-end="3051">El sistema consulta todas las reservas en MongoDB.</p>
</li>
<li data-start="3052" data-end="3075">
<p data-start="3055" data-end="3075">Se muestra la lista.</p>
</li>
</ol>
<hr data-start="3077" data-end="3080">
<h2 data-start="3082" data-end="3119">🔵 CU04 – Consultar Reserva por ID</h2>
<p data-start="3121" data-end="3249"><strong data-start="3121" data-end="3141">Actor principal:</strong> Cliente / Recepcionista<br data-start="3165" data-end="3168">
<strong data-start="3168" data-end="3184">Descripción:</strong><br data-start="3184" data-end="3187">
Consulta información de una reserva específica mediante su ID.</p>
<p data-start="3251" data-end="3272"><strong data-start="3251" data-end="3270">Precondiciones:</strong></p>
<ul data-start="3273" data-end="3299">
<li data-start="3273" data-end="3299">
<p data-start="3275" data-end="3299">La reserva debe existir.</p>
</li>
</ul>
<p data-start="3301" data-end="3323"><strong data-start="3301" data-end="3321">Postcondiciones:</strong></p>
<ul data-start="3324" data-end="3363">
<li data-start="3324" data-end="3363">
<p data-start="3326" data-end="3363">Se muestra información de la reserva.</p>
</li>
</ul>
<p data-start="3365" data-end="3387"><strong data-start="3365" data-end="3385">Flujo principal:</strong></p>
<ol data-start="3388" data-end="3490">
<li data-start="3388" data-end="3412">
<p data-start="3391" data-end="3412">Usuario ingresa ID.</p>
</li>
<li data-start="3413" data-end="3447">
<p data-start="3416" data-end="3447">El sistema valida existencia.</p>
</li>
<li data-start="3448" data-end="3490">
<p data-start="3451" data-end="3490">El sistema retorna datos de la reserva.</p>
</li>
</ol>
<hr data-start="3492" data-end="3495">
<h2 data-start="3497" data-end="3528">🔵 CU05 – Registrar Check-In</h2>
<p data-start="3530" data-end="3627"><strong data-start="3530" data-end="3550">Actor principal:</strong> Recepcionista<br data-start="3564" data-end="3567">
<strong data-start="3567" data-end="3583">Descripción:</strong><br data-start="3583" data-end="3586">
Registra la llegada del huésped al hotel.</p>
<p data-start="3629" data-end="3650"><strong data-start="3629" data-end="3648">Precondiciones:</strong></p>
<ul data-start="3651" data-end="3715">
<li data-start="3651" data-end="3679">
<p data-start="3653" data-end="3679">La reserva debe existir.</p>
</li>
<li data-start="3680" data-end="3715">
<p data-start="3682" data-end="3715">El estado debe ser <strong data-start="3701" data-end="3714">pendiente</strong>.</p>
</li>
</ul>
<p data-start="3717" data-end="3739"><strong data-start="3717" data-end="3737">Postcondiciones:</strong></p>
<ul data-start="3740" data-end="3771">
<li data-start="3740" data-end="3771">
<p data-start="3742" data-end="3771">El estado pasa a <strong data-start="3759" data-end="3770">checkin</strong>.</p>
</li>
</ul>
<p data-start="3773" data-end="3795"><strong data-start="3773" data-end="3793">Flujo principal:</strong></p>
<ol data-start="3796" data-end="3916">
<li data-start="3796" data-end="3829">
<p data-start="3799" data-end="3829">El recepcionista ingresa ID.</p>
</li>
<li data-start="3830" data-end="3863">
<p data-start="3833" data-end="3863">El sistema valida el estado.</p>
</li>
<li data-start="3864" data-end="3893">
<p data-start="3867" data-end="3893">Actualiza a <strong data-start="3879" data-end="3890">checkin</strong>.</p>
</li>
<li data-start="3894" data-end="3916">
<p data-start="3897" data-end="3916">Confirma operación.</p>
</li>
</ol>
<hr data-start="3918" data-end="3921">
<h2 data-start="3923" data-end="3955">🔵 CU06 – Registrar Check-Out</h2>
<p data-start="3957" data-end="4044"><strong data-start="3957" data-end="3977">Actor principal:</strong> Recepcionista<br data-start="3991" data-end="3994">
<strong data-start="3994" data-end="4010">Descripción:</strong><br data-start="4010" data-end="4013">
Registra la salida del huésped.</p>
<p data-start="4046" data-end="4067"><strong data-start="4046" data-end="4065">Precondiciones:</strong></p>
<ul data-start="4068" data-end="4114">
<li data-start="4068" data-end="4114">
<p data-start="4070" data-end="4114">La reserva debe estar en estado <strong data-start="4102" data-end="4113">checkin</strong>.</p>
</li>
</ul>
<p data-start="4116" data-end="4138"><strong data-start="4116" data-end="4136">Postcondiciones:</strong></p>
<ul data-start="4139" data-end="4174">
<li data-start="4139" data-end="4174">
<p data-start="4141" data-end="4174">La reserva cambia a <strong data-start="4161" data-end="4173">checkout</strong>.</p>
</li>
</ul>
<p data-start="4176" data-end="4198"><strong data-start="4176" data-end="4196">Flujo principal:</strong></p>
<ol data-start="4199" data-end="4318">
<li data-start="4199" data-end="4229">
<p data-start="4202" data-end="4229">Recepcionista ingresa ID.</p>
</li>
<li data-start="4230" data-end="4262">
<p data-start="4233" data-end="4262">El sistema verifica estado.</p>
</li>
<li data-start="4263" data-end="4293">
<p data-start="4266" data-end="4293">Actualiza a <strong data-start="4278" data-end="4290">checkout</strong>.</p>
</li>
<li data-start="4294" data-end="4318">
<p data-start="4297" data-end="4318">Muestra confirmación.</p>
</li>
</ol>
<hr data-start="4320" data-end="4323">
<h2 data-start="4325" data-end="4354">🔵 CU07 – Crear Habitación</h2>
<p data-start="4356" data-end="4456"><strong data-start="4356" data-end="4376">Actor principal:</strong> Administrador<br data-start="4390" data-end="4393">
<strong data-start="4393" data-end="4409">Descripción:</strong><br data-start="4409" data-end="4412">
Registra una nueva habitación en el sistema.</p>
<p data-start="4458" data-end="4479"><strong data-start="4458" data-end="4477">Precondiciones:</strong></p>
<ul data-start="4480" data-end="4520">
<li data-start="4480" data-end="4520">
<p data-start="4482" data-end="4520">Datos completos: tipo, precio, estado.</p>
</li>
</ul>
<p data-start="4522" data-end="4544"><strong data-start="4522" data-end="4542">Postcondiciones:</strong></p>
<ul data-start="4545" data-end="4591">
<li data-start="4545" data-end="4591">
<p data-start="4547" data-end="4591">Habitación registrada y lista para reservas.</p>
</li>
</ul>
<p data-start="4593" data-end="4615"><strong data-start="4593" data-end="4613">Flujo principal:</strong></p>
<ol data-start="4616" data-end="4759">
<li data-start="4616" data-end="4649">
<p data-start="4619" data-end="4649">Administrador ingresa datos.</p>
</li>
<li data-start="4650" data-end="4697">
<p data-start="4653" data-end="4697">El sistema valida que no exista conflicto.</p>
</li>
<li data-start="4698" data-end="4735">
<p data-start="4701" data-end="4735">Se registra en la base de datos.</p>
</li>
<li data-start="4736" data-end="4759">
<p data-start="4739" data-end="4759">Muestra ID generado.</p>
</li>
</ol>
<hr data-start="4761" data-end="4764">
<h2 data-start="4766" data-end="4796">🔵 CU08 – Editar Habitación</h2>
<p data-start="4798" data-end="4910"><strong data-start="4798" data-end="4818">Actor principal:</strong> Administrador<br data-start="4832" data-end="4835">
<strong data-start="4835" data-end="4851">Descripción:</strong><br data-start="4851" data-end="4854">
Permite modificar los datos de una habitación existente.</p>
<p data-start="4912" data-end="4934"><strong data-start="4912" data-end="4932">Flujo principal:</strong></p>
<ol data-start="4935" data-end="5063">
<li data-start="4935" data-end="4965">
<p data-start="4938" data-end="4965">Ingresa ID de habitación.</p>
</li>
<li data-start="4966" data-end="5002">
<p data-start="4969" data-end="5002">Modifica tipo, precio o estado.</p>
</li>
<li data-start="5003" data-end="5038">
<p data-start="5006" data-end="5038">El sistema valida y actualiza.</p>
</li>
<li data-start="5039" data-end="5063">
<p data-start="5042" data-end="5063">Muestra confirmación.</p>
</li>
</ol>
<hr data-start="5065" data-end="5068">
<h2 data-start="5070" data-end="5102">🔵 CU09 – Eliminar Habitación</h2>
<p data-start="5104" data-end="5163"><strong data-start="5104" data-end="5124">Actor principal:</strong> Administrador<br data-start="5138" data-end="5141">
<strong data-start="5141" data-end="5161">Flujo principal:</strong></p>
<ol data-start="5164" data-end="5266">
<li data-start="5164" data-end="5180">
<p data-start="5167" data-end="5180">Ingresa ID.</p>
</li>
<li data-start="5181" data-end="5215">
<p data-start="5184" data-end="5215">El sistema valida existencia.</p>
</li>
<li data-start="5216" data-end="5243">
<p data-start="5219" data-end="5243">Elimina la habitación.</p>
</li>
<li data-start="5244" data-end="5266">
<p data-start="5247" data-end="5266">Confirma operación.</p>
</li>
</ol>
<hr data-start="5268" data-end="5271">
<h2 data-start="5273" data-end="5305">🔵 CU10 – Listar Habitaciones</h2>
<p data-start="5307" data-end="5381"><strong data-start="5307" data-end="5327">Actor principal:</strong> Cualquier usuario autorizado<br data-start="5356" data-end="5359">
<strong data-start="5359" data-end="5379">Flujo principal:</strong></p>
<ol data-start="5382" data-end="5458">
<li data-start="5382" data-end="5412">
<p data-start="5385" data-end="5412">Usuario solicita listado.</p>
</li>
<li data-start="5413" data-end="5458">
<p data-start="5416" data-end="5458">El sistema retorna todas las habitaciones.</p>
</li>
</ol>
<hr data-start="5460" data-end="5463">
<h2 data-start="5465" data-end="5505">🔵 CU11 – Consultar Habitación por ID</h2>
<p data-start="5507" data-end="5576"><strong data-start="5507" data-end="5527">Actor principal:</strong> Cliente / Administrador<br data-start="5551" data-end="5554">
<strong data-start="5554" data-end="5574">Flujo principal:</strong></p>
<ol data-start="5577" data-end="5650">
<li data-start="5577" data-end="5601">
<p data-start="5580" data-end="5601">Usuario ingresa ID.</p>
</li>
<li data-start="5602" data-end="5650">
<p data-start="5605" data-end="5650">El sistema muestra detalles de la habitación.</p>
</li>
</ol>
<hr data-start="5652" data-end="5655">
<h1 data-start="5657" data-end="5694">⭐ <strong data-start="5661" data-end="5692">