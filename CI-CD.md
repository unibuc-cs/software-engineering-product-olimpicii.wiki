<html>
<body>
<!--StartFragment--><html><head></head><body><h1><strong>CI/CD</strong></h1>
<h2><strong>Descriere</strong></h2>
<p>Acest document descrie pipeline-ul de <strong>Continuous Integration (CI)</strong> si <strong>Continuous Deployment/Delivery (CD)</strong> utilizat in proiectul Unity, asigurand un proces automatizat de construire, testare si publicare a versiunilor jocului.</p>
<h2><strong>Scopul Implementarii CI/CD</strong></h2>
<ul>
<li><strong>Testare automata</strong> – Rularea testelor unitare pentru verificarea functionalitatilor.</li>
<li><strong>Deployment automatizat</strong> – Publicarea versiunilor stabile in medii de staging si productie.</li>
</ul>
<h2><strong>Tehnologii Utilizate</strong></h2>
<ul>
<li><strong>game-ci/unity-builder</strong> – Automatizarea build-urilor pentru Unity.</li>
<li><strong>Testare unitara cu Unity Test Framework</strong> – Asigurarea calitatii codului.</li>
<li><strong>Publicare automata pe Itch.io/GitHub Releases</strong> – Distributia versiunilor finale.</li>
</ul>
<h2><strong>Mediile Utilizate in CI/CD</strong></h2>
<h3><strong>1. Development (Dev)</strong></h3>
<ul>
<li>Dezvoltare si testare initiala.</li>
<li>Cod in faza de modificare frecventa.</li>
<li>Build de tip <strong>Debug</strong>, utilizat pentru debugging si depanare.</li>
<li>Jucatorii nu au acces la acest mediu.</li>
</ul>
<h3><strong>2. Staging</strong></h3>
<ul>
<li>Mediu de testare inainte de lansare.</li>
<li>Build de tip <strong>Release</strong>, dar inca in verificare.</li>
<li>Teste unitare si de gameplay pentru stabilitate.</li>
<li>Simuleaza mediul de productie pentru detectarea bug-urilor.</li>
</ul>
<h3><strong>3. Production (Prod)</strong></h3>
<ul>
<li>Mediu final, destinat utilizatorilor.</li>
<li>Versiuni complet testate si optimizate.</li>
<li>Publicare automata a versiunilor stabile.</li>
<li>Fara debugging activ.</li>
</ul>
<h2><strong>Etapele Pipeline-ului CI/CD</strong></h2>
<ol>
<li><strong>Obtinerea codului sursa</strong> – Cloneaza repository-ul.</li>
<li><strong>Setarea mediului</strong> – Instaleaza dependintele Unity.</li>
<li><strong>Compilarea codului</strong> – Rularea Unity Build Script.</li>
<li><strong>Rularea testelor unitare</strong> – Validarea functionalitatilor jocului.</li>
<li><strong>Publicarea rezultatelor testelor</strong> – Incarcare in GitHub.</li>
<li><strong>Arhivare si creare Release</strong> – Generare fisier .zip cu build-ul final.</li>
<li><strong>Distribuire pe platforme</strong> – Publicare pe Itch.io/GitHub Releases.</li>
</ol>
<h2><strong>Diferente intre medii</strong></h2>

Caracteristica | Development (Dev) | Staging | Production
-- | -- | -- | --
Tip de Build | Debug | Release | Release optimizat
Nivel de Testare | Minimala | Extinsa | Complet verificata
Stabilitate | Instabil | Relativ stabil | Foarte stabil
Public Disponibil? | Nu | Doar pentru testeri | Da


<h2><strong>Concluzie</strong></h2>
<p>Pipeline-ul de CI/CD asigura un <strong>proces eficient si automatizat</strong> de dezvoltare si lansare a versiunilor jocului. Acesta permite livrarea rapida a actualizarilor, testarea riguroasa si distribuirea usoara catre utilizatori.</p></body></html><!--EndFragment-->
</body>
</html>

Configurarea Specifica a Pipeline-ului CI/CD

Pipeline-ul CI/CD a fost configurat pentru a automatiza diferite etape de testare si implementare:

Teste Unitare

Testele automate au fost rulate de fiecare data cand codul nou a fost impins in branch-ul de dezvoltare.

S-a utilizat Unity's Test Framework (sau un alt instrument de testare) pentru a asigura functionarea corecta a partilor individuale ale codului jocului.

Teste de Build

La fiecare commit, proiectul a fost construit pentru a verifica daca modificarile nu au afectat integritatea build-ului.

S-au utilizat instrumente precum game-ci/unity-builder pentru a automatiza procesul de build in cadrul pipeline-ului CI, asigurand integrarea continua si reducand interventia manuala.

Teste cu Utilizatori

La fiecare doua saptamani, un grup de studenti a testat manual jocul, oferind feedback asupra bug-urilor, problemelor de gameplay si sugestiilor de functionalitate.

Aceste teste s-au axat pe experienta utilizatorului, asigurandu-se ca jocul este atractiv, lipsit de bug-uri si placut de jucat.