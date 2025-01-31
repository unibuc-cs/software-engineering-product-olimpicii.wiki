
## Product Vision
Acest proiect este un joc 3D endless runner, inspirat din reclamele pentru jocul Top War, in care jucatorul controleaza o echipa de soldati care avanseaza continuu printr-un mediu generat procedural. Pe parcurs, jucatorul trebuie sa ia decizii strategice la portile de checkpoint, sa depaseasca obstacole din ce in ce mai dificile si sa infrunte valuri de inamici care devin tot mai numerosi.

Jocul este conceput pentru a oferi o experienta dinamica si strategica, unde fiecare alegere conteaza si poate influenta supravietuirea echipei. Fiecare sesiune este diferita datorita generarii procedurale a obstacolelor si inamicilor, incurajand jucatorul sa gaseasca mereu noi strategii pentru a progresa cat mai mult.

Scopul jocului este de a ajunge cat mai departe, iar scorul se bazeaza pe distanta parcursa. Soldatii sunt controlati folosind tastele A si D, permitand miscare stanga-dreapta.

---
## Cerinte pentru Dezvoltator

1. **Moduri de joc**
   - Jocul va avea un mod single-player bazat pe progresul jucatorului printr-un mediu procedurally generated, infruntand obstacole si inamici care devin tot mai dificili.
   - Jocul va include multiple tipuri de checkpoint (găuri matematice, bariere destructibile sau efecte negative) care sunt alese de jucator pe parcursul sesiunii.

2. **Salvarea scorurilor**
   - Jocul trebuie sa permita salvarea scorurilor obtinute pe parcursul sesiunii si sa afiseze scorul maxim atins, oferind o functionalitate de comparare a scorurilor pe sesiuni multiple.
   - Istoricul scorurilor trebuie sa fie accesibil in meniul principal sau in sectiunea dedicata de scoruri.

3. **Generare Procedurala**
   - Jocul va genera harti procedurale pentru fiecare sesiune, astfel incat fiecare sesiune va oferi o experienta unica.
   - Obiectele, inamicii si barierele vor fi plasate aleatoriu pe harta generata.

4. **Mecanici de joc si Interactiune**
   - Jucatorul va lua decizii strategice la portile matematice sau la bariera destructibila, alegand intre optiuni ce vor modifica numarul de soldati sau conditiile de joc.
   - Mecanica de crestere a soldatilor prin colectarea lor pe parcursul jocului, iar fiecare 10 soldati vor deveni super soldati care vor ajuta la distrugerea inamicilor.
   - Bariere destructibile vor oferi o alegere intre a le distruge (cu costuri) sau a accepta un efect negativ garantat.

5. **Performanta si Tehnologii**
   - Jocul va fi dezvoltat folosind Unity si C#, iar pentru redarea graficii si simularea mediului, se va utiliza OpenGL sau DirectX, in functie de platforma.
   - Performanta jocului va trebui sa fie optimizata pentru a asigura un minim de 30 FPS pe configuratii medii de sistem.
   - Implementarea unui sistem de salvare locala (folosind fisiere sau o baza de date simpla pentru scoruri si progres) este esentiala.

6. **Usurinta in Folosire**
   - Interfata utilizatorului (UI) va fi simpla, intuitiva si va include un meniu de optiuni, scoruri si progres.

7. **Pipeline CI/CD pentru Testare si Livrare**
   - Trebuie sa existe un pipeline CI/CD pentru automatizarea livrarii si testarii produsului, astfel incat jocul sa fie usor de implementat, testat si actualizat pe diverse platforme.

## Cerinte pentru Utilizator

1. **Timp de Incarcare**
   - Jocul trebuie sa se incarce in maxim 5 secunde de la deschiderea aplicatiei.

2. **Suport pentru Performanta**
   - Jocul trebuie sa ruleze la un minim de 30 FPS pe majoritatea sistemelor, fara probleme de performanta, chiar si in momentele de intensitate mare a jocului (ex. valuri mari de inamici).

3. **Compatibilitate**
   - Jocul va fi compatibil cu sistemele de operare Windows.
   - Nu sunt necesare cerinte hardware speciale, insa jocul ar trebui sa ruleze bine pe configuratii standard de PC.

4. **Interfata Usor de Folosit**
   - Jocul trebuie sa aiba o interfata prietenoasa si usor de navigat, cu optiuni clare pentru a incepe jocul, pentru a accesa istoricul scorurilor si pentru a configura optiuni suplimentare.
   - Informatia privind scorul si progresul trebuie sa fie vizibila in timp real, iar utilizatorii trebuie sa poata accesa cu usurinta meniurile de joc si setarile.

5. **Progres si Feedback Vizual**
   - Jocul trebuie sa furnizeze feedback vizual clar pentru progresul jucatorului (ex. distanta parcursa, numarul de soldati adunati, modificarile de la portile matematice).
   - Jucatorul va observa evolutia jocului pe masura ce progreseaza, cu obstacole si inamici care devin mai dificili.

---

## Demo

Demo al jocului [link YouTube](https://youtu.be/wX3qRsKyfOE).

---


## Features

- Porti cu Operatii Matematice – La anumite checkpoint-uri, jucatorul trebuie sa aleaga intre doua optiuni, fiecare aplicand o operatie matematica asupra numarului de soldati. (Exemplu: +2 sau x2, -5 sau sqrt(x) + 1).
- Bariere de Dificultate Crescuta – Pe masura ce jucatorul avanseaza, apar bariere care necesita tot mai multi soldati pentru a fi depasite.
- Porti cu Bariera Destructibila sau Efect Negativ – Jucatorul poate alege sa doboare o bariera care devine din ce in ce mai greu de distrus sau sa accepte un efect negativ garantat.
- Inamici Progresivi (Zombie) – Pe parcursul jocului, se spawneaza zombie care cresc in numar si devin o amenintare din ce in ce mai mare.
- Sistem de Super Soldati – La fiecare 10 soldati adunati, unul se transforma intr-un super soldat care trage mult mai rapid.
- Scor Bazat pe Distanta – Scorul jucatorului este calculat in functie de distanta parcursa.
- High Score – Cel mai mare scor obtinut este salvat si poate fi vizualizat pentru a incuraja rejucabilitatea.
- Game Over Cand Soldatii Ajung la 0 – Daca toti soldatii sunt pierduti in lupta, jocul se incheie.


---

## Povesti ale Utilizatorilor

1. Ca jucator, vreau sa imi pot salva scorul maxim obtinut, astfel incat sa pot compara progresul meu intre sesiuni si sa incerc sa imbunatatesc performanta.
2. Ca jucator, vreau sa am o harta generata procedural, ceea ce va duce la o experienta diferita.
3. Ca jucator, vreau ca dificultatea obstacolelor si numarul de inamici sa creasca progresiv, astfel incat jocul sa ramana o provocare constanta si sa necesite strategii adaptabile.
4. Ca jucator, vreau sa am posibilitatea de a vedea pe ecran efectele alegerilor mele la portile matematice, astfel incat sa pot intelege rapid impactul lor asupra numarului de soldati.
5. Ca jucator, vreau ca checkpoint-urile sa fie distribuite la intervale regulate si sa alterneze intre porti matematice, bariere si porti duale, astfel incat sa am variatie in decizii si provocari.
6. Ca jucator, vreau ca distanta parcursa sa fie afisata in timp real, astfel incat sa pot sti cat de aproape sunt de recordul meu personal.
7. Ca jucator, vreau ca soldatii mei sa creasca in putere pe masura ce avansez.
8. Ca designer de nivel, vreau sa pot modifica usor layout-ul, astfel incat sa pot face schimbari in functie de feedback intr-un timp scurt.
9. Ca jucator, vreau sa am o experienta de joc rejucabila, diferita de la sesiune la sesiune.


