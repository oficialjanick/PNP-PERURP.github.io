<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Pagina Web PNP- PERURP</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
*{
    box-sizing:border-box;
    font-family: Arial, Helvetica, sans-serif;
}

body{
    margin:0;
    background:#f1f3f5;
}

/* HEADER */
header{
    background:linear-gradient(135deg,#0b3d0b,#145214);
    color:white;
    padding:20px;
    display:flex;
    align-items:center;
    gap:20px;
    box-shadow:0 4px 10px rgba(0,0,0,0.3);
}

header img{
    width:80px;
}

header h1{
    margin:0;
    font-size:26px;
}

/* NAV */
nav{
    background:#0b3d0b;
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
}

nav button{
    background:none;
    border:none;
    color:white;
    padding:15px 20px;
    cursor:pointer;
    font-size:15px;
}

nav button:hover{
    background:#1f7a1f;
}

/* CONTENT */
main{
    padding:30px;
}

.section{
    display:none;
    background:white;
    padding:30px;
    border-radius:12px;
    box-shadow:0 8px 20px rgba(0,0,0,0.15);
}

.section h2{
    color:#0b3d0b;
}

/* SUBMENU */
.submenu{
    margin-bottom:20px;
}

.submenu button{
    background:#0b3d0b;
    color:white;
    border:none;
    padding:10px 18px;
    margin:5px;
    cursor:pointer;
    border-radius:6px;
}

.submenu button:hover{
    background:#1f7a1f;
}

.subpage{
    display:none;
}

/* FOOTER */
footer{
    background:#0b3d0b;
    color:white;
    text-align:center;
    padding:14px;
    margin-top:40px;
}
</style>
</head>

<body>

<header>
  <img src=https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSyqg0adWMk2Cr5nwkDgAIt_16DTBw6wR36nQ&s alt="Logo PNP">
  
<h1> Información PNP - PERÚRP </h1>
</header>

<nav>
<button onclick="showSection('info')">Información📄</button>
<button onclick="showSection('funcion')">Función🚔</button>
<button onclick="showSection('penales')">Códigos Penales📗</button>
<button onclick="showSection('faltas')">Faltas⛔</button>
<button onclick="showSection('argumentos')">Argumentos📒</button>
<button onclick="showSection('derechos')">Derechos y Protocolos📙</button>
<button onclick="showSection('radiales')">Códigos Radiales📢</button>
</nav>

<main>

<section id="info" class="section">
<h2>Información de la PNP 📜</h2>
<p> 
La Policía Nacional del Perú es la institución del Estado encargada de garantizar el orden interno, la seguridad ciudadana y el cumplimiento de la ley en todo el territorio nacional. Depende del Ministerio del Interior y actúa en defensa de la sociedad, protegiendo la vida, la integridad y los bienes de las personas.

Su labor se basa en la prevención, investigación y combate del delito, así como en el mantenimiento del orden público y la paz social. También cumple funciones de control del tránsito, apoyo en situaciones de emergencia, atención a desastres naturales y colaboración con el sistema de justicia mediante el cumplimiento de disposiciones judiciales.

La actuación policial se rige por principios como la legalidad, la disciplina, el respeto a los derechos humanos, la honestidad y la vocación de servicio. El uso de la fuerza se aplica de manera responsable y proporcional, priorizando siempre la protección de la ciudadanía.

La Policía Nacional del Perú cuenta con diversas especialidades orientadas a la seguridad ciudadana, la investigación criminal, la policía comunitaria, las operaciones especiales y la lucha contra el crimen organizado. Sus integrantes reciben formación profesional, ética y operativa en escuelas policiales, con el objetivo de servir a la población con eficiencia, compromiso y responsabilidad.

</section>

<section id="funcion" class="section">
<h2>Función de la PNP 🚔</h2>
<p>
Mantener el orden público, prevenir delitos, investigar infracciones,
proteger la vida y los bienes de la ciudadanía.
</p>
</section><section id="penales" class="section">
<h2>Códigos Penales 📗</h2>

<div class="submenu">
    <button onclick="showSubPage('cp0')">Principios</button>
    <button onclick="showSubPage('cp1')">Vida y Salud</button>
    <button onclick="showSubPage('cp2')">Libertad y Honor</button>
    <button onclick="showSubPage('cp3')">Patrimonio</button>
    <button onclick="showSubPage('cp4')">Seguridad Pública</button>
    <button onclick="showSubPage('cp5')">Delitos Informáticos</button>
    <button onclick="showSubPage('cp6')">Administración Pública</button>
</div>

<!-- PRINCIPIOS -->
<div id="cp0" class="subpage">
<p>
<b>Artículo I – Principio de Legalidad</b><br>
No hay delito ni pena sin ley previa.<br><br>

<b>Artículo II – Principio de Responsabilidad</b><br>
La pena requiere dolo o culpa.<br><br>

<b>Artículo III – Fines de la Pena</b><br>
Función preventiva, protectora y resocializadora.<br><br>

<b>Artículo IV – Tentativa</b><br>
Inicio de ejecución del delito sin consumación → pena atenuada.
</p>
</div>

<!-- VIDA, CUERPO Y SALUD -->
<div id="cp1" class="subpage">
<p>
<b>Art. 106 – Homicidio Simple</b><br>
Pena: 6 a 20 años.<br><br>

<b>Art. 108 – Homicidio Calificado</b><br>
Pena: no menor de 15 años.<br><br>

<b>Art. 108-B – Feminicidio</b><br>
Pena: 20 años o cadena perpetua.<br><br>

<b>Art. 107 – Parricidio</b><br>
Pena: no menor de 15 años.<br><br>

<b>Art. 121 – Lesiones Graves</b><br>
Pena: 6 a 12 años.<br><br>

<b>Art. 124 – Lesiones Culposas</b><br>
Pena: 1 a 4 años.<br><br>

<b>Art. 128 – Exposición a Peligro</b><br>
Pena: 1 a 4 años.
</p>
</div>

<!-- LIBERTAD Y HONOR -->
<div id="cp2" class="subpage">
<p>
<b>Art. 152 – Secuestro</b><br>
Pena: 20 a 30 años.<br><br>

<b>Art. 153 – Trata de Personas</b><br>
Pena: 8 a 15 años.<br><br>

<b>Art. 157 – Coacción</b><br>
Pena: 1 a 4 años.<br><br>

<b>Art. 159 – Violación de Domicilio</b><br>
Pena: 6 meses a 2 años.<br><br>

<b>Art. 176-B – Acoso Sexual</b><br>
Pena: 3 a 5 años.<br><br>

<b>Art. 154 – Amenaza</b><br>
Pena: hasta 1 año o multa.
</p>
</div>

<!-- PATRIMONIO -->
<div id="cp3" class="subpage">
<p>
<b>Art. 185 – Hurto Simple</b><br>
Pena: 1 a 3 años.<br><br>

<b>Art. 186 – Hurto Agravado</b><br>
Pena: 3 a 7 años.<br><br>

<b>Art. 188 – Robo Simple</b><br>
Pena: 3 a 8 años.<br><br>

<b>Art. 189 – Robo Agravado</b><br>
Pena: 12 a 20 años.<br><br>

<b>Art. 200 – Extorsión</b><br>
Pena: 10 a 15 años.<br><br>

<b>Art. 197 – Estafa Agravada</b><br>
Pena: 4 a 8 años.<br><br>

<b>Art. 194 – Receptación</b><br>
Pena: 2 a 4 años.<br><br>

<b>Art. 205 – Daño Simple</b><br>
Pena: 1 a 3 años.<br><br>

<b>Art. 202 – Usurpación</b><br>
Pena: 2 a 5 años.
</p>
</div>

<!-- SEGURIDAD PÚBLICA -->
<div id="cp4" class="subpage">
<p>
<b>Art. 317 – Asociación Ilícita</b><br>
Pena: 3 a 6 años.<br><br>

<b>Art. 273 – Peligro Común</b><br>
Pena: 3 a 10 años.<br><br>

<b>Art. 279 – Tenencia Ilegal de Armas</b><br>
Pena: 6 a 15 años.<br><br>

<b>Art. 296 – Tráfico Ilícito de Drogas</b><br>
Pena: 8 a 15 años.<br><br>

<b>Art. 274 – Conducción en Ebriedad</b><br>
Pena: 6 meses a 2 años + inhabilitación.
</p>
</div>

<!-- DELITOS INFORMÁTICOS -->
<div id="cp5" class="subpage">
<p>
<b>Art. 4-A – Acceso Ilegítimo (Hacking)</b><br>
Pena: 1 a 4 años.<br><br>

<b>Art. 5-B – Fraude Informático</b><br>
Pena: 3 a 7 años.<br><br>

<b>Art. 427 – Falsificación de Documentos</b><br>
Pena: 2 a 10 años.
</p>
</div>

<!-- ADMINISTRACIÓN PÚBLICA -->
<div id="cp6" class="subpage">
<p>
<b>Art. 397 – Cohecho</b><br>
Pena: 4 a 8 años.<br><br>

<b>Art. 387 – Peculado Doloso</b><br>
Pena: 4 a 8 años.<br><br>

<b>Art. 367 – Violencia y Resistencia a la Autoridad</b><br>
Pena: 3 a 7 años.<br><br>

<b>Art. 368 – Resistencia a la Autoridad</b><br>
Pena: 3 a 6 años.<br><br>

<b>Art. 370 – Fuga de Presos</b><br>
Pena: 2 a 4 años.<br><br>

<b>Art. 402 – Denuncia Falsa</b><br>
Pena: 6 meses a 2 años.
</p>
</div>

</section>


<section id="faltas" class="section">
<h2>Faltas ⛔</h2>
<p>
Acciones leves que afectan el orden público y la convivencia social,
sancionadas conforme a ley.
</p>
</section>

<section id="argumentos" class="section">
<h2>Argumentos de Intervención PNP 📒</h2>
<p>
La intervención policial se fundamenta en flagrancia, mandato judicial,
prevención del delito y protección de derechos fundamentales.
</p>
</section>

<!-- DERECHOS Y PROTOCOLOS -->
<section id="derechos" class="section">
<h2>Derechos del Detenido y Protocolos PNP 📙</h2>

<div class="submenu">
<button onclick="showSubPage('der1')">Derechos📄</button>
<button onclick="showSubPage('der2')">Protocolos📜</button>
<button onclick="showSubPage('der3')">Finalización🚔</button>
</div>

<div id="der1" class="subpage">
<p>
1. Derecho a ser informado de los cargos y motivos de la detención.<br><br>
2. Derecho a guardar silencio; todo lo dicho podrá ser usado en su contra.<br><br>
3. Derecho a comida, bebida y atención médica si es necesario.<br><br>
4. Derecho a un abogado particular o proporcionado por el Estado.<br><br>
5. Derecho a una llamada frente a un funcionario (máx. 2 minutos).<br><br>
¿Ha entendido sus derechos?  
Si no los entiende, se leen hasta 3 veces; de persistir, el arresto procede igual.
</p>
</div>

<div id="der2" class="subpage">
<p>
• Llegar a comisaría asignada.<br>
• Informar por radio: “Unidad ___ inicia procesamiento al 10-15”.<br>
• Identificar al detenido y verificar antecedentes.<br>
• Retirar y guardar objetos ilegales como evidencia.<br>
• Informar cargos con trato respetuoso.
</p>
</div>

<div id="der3" class="subpage">
<p>
• Asignar sanciones justas.<br>
• Encarcelar o liberar según corresponda.<br>
• Informar liberación por radio.<br>
• Mantener conducta profesional.<br>
• Reportar “10-98 – Procesamiento finalizado”.
</p>
</div>
</section>

<!-- RADIALES -->
<section id="radiales" class="section">
<h2>Códigos Radiales PNP 📢</h2>

<div class="submenu">
<button onclick="showSubPage('rad1')">Códigos 10</button>
<button onclick="showSubPage('rad2')">Emergencias</button>
<button onclick="showSubPage('rad3')">Escena</button>
</div>

<div id="rad1" class="subpage">
<p>
10-0 Precaución máxima<br>
10-4 Entendido<br>
10-8 En servicio<br>
10-15 Detenido<br>
10-20 Ubicación<br>
10-30 Riesgo<br>
10-32 Apoyo<br>
10-76 En camino
</p>
</div>

<div id="rad2" class="subpage">
<p>
10-33 Emergencia<br>
10-50 Accidente<br>
10-52 Ambulancia<br>
10-55 Sospechoso armado<br>
10-80 Persecución<br>
10-97 Llegada<br>
10-98 Finalizado
</p>
</div>

<div id="rad3" class="subpage">
<p>
Código 1: Sin luces ni sirena<br>
Código 2: Con luces<br>
Código 3: Luces y sirena<br>
Código 4: Situación controlada<br>
Código 5: Observación discreta
</p>
</div>
</section>

</main>

<footer>

</footer>

<script>
function showSection(id){
    document.querySelectorAll('.section').forEach(s=>s.style.display='none');
    document.getElementById(id).style.display='block';
    document.querySelectorAll('.subpage').forEach(sp=>sp.style.display='none');
}

function showSubPage(id){
    document.querySelectorAll('.subpage').forEach(sp=>sp.style.display='none');
    document.getElementById(id).style.display='block';
}

showSection('info');
</script>

</body>
</html>
