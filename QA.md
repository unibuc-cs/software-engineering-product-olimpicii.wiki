# Planul de Testare

## Obiectivele Testarii
Pentru a asigura buna functionare a jocului si o experienta placuta pentru utilizatori, am conceput planul de testare avand in vedere urmatoarele aspecte:

1. **Mecanica jocului** - Functionalitatea diverselor features implementate, precum:
   - Portile de multiplicare
   - Spawnarea corecta a soldatilor
   - Comportamentul inamicilor
2. **Elemente UI** - Reactia la input, calitatea si vizibilitatea butoanelor, lipsa elementelor suprapuse.
3. **Performanta** - Stabilitatea jocului si optimizarea resurselor.
4. **Securitatea** - Prevenirea exploatarii bug-urilor.
5. **Elemente UX** - Nivelul de dificultate progresiv, jocul trebuie sa fie intuitiv.

---

## Procesul Testarii
In fiecare etapa a **SDLC (Software Development Life Cycle)**, am inclus si testarea:

1. **Planificare si Analiza** - Stabilirea criteriilor de testare si definirea vaga a scenariilor de test.
2. **Dezvoltare si Design** - Testare individuala realizata de fiecare dezvoltator pentru verificarea functionalitatii feature-ului implementat.
3. **Testare** - Dupa ce dezvoltatorul valideaza implementarea, alti doi membri ai echipei testeaza feature-ul, impreuna cu o regresie pentru a verifica impactul asupra altor zone ale jocului.
4. **Mentenanta** - Regresii saptamanale efectuate de un membru al echipei pentru a detecta eventuale probleme.

---

## Metodele Testarii

1. **Testare Functionala**
   - Testarea mecanicii jocului.
   - Fiecare membru al echipei isi testeaza individual feature-ul implementat.
   - Ulterior, alti doi colegi din echipa valideaza implementarea.

2. **Regression Testing**
   - Re-verificarea functionalitatilor existente dupa implementarea unor noi caracteristici.
   - Regresie saptamanala pentru identificarea problemelor neasteptate.

3. **Testarea Performantei**
   - Asigurarea stabilitatii si fluiditatii jocului.
   - Testarea pe diverse dispozitive pentru identificarea diferentelor (lag, timp de raspuns etc.).

4. **User Testing**
   - Testarea elementelor **UX/UI**.
   - Prezentarea jocului unor persoane fara experienta in dezvoltarea software.
   - Feedback-ul obtinut ajuta la imbunatatirea experientei utilizatorului.

5. **Security Testing**
   - Desi jocul este **singleplayer**, s-au verificat posibile exploatari ale bug-urilor.
   - Prevenirea utilizarii bug-urilor existente pana la aplicarea fix-urilor.

---

## Rezultatele Testarii

1. **Rezolvarea Bug-urilor**
   - In urma testarii functionale si de regresie, s-au descoperit si raportat bug-uri dezvoltatorului.
   - *Exemplu*: Scorul nu ramanea pe ecran dupa restartarea jocului.

2. **Modificari UX/UI**
   - Feedback-ul utilizatorilor a ajutat la imbunatatirea experientei jocului.
   - *Exemple*: 
     - Dificultatea citirii cifrelor de pe portile de multiplicare.
     - Inamicii apareau prea rar, afectand dinamica jocului.

---

### Concluzie
Acest plan de testare asigura functionarea corecta a jocului, optimizarea resurselor si o experienta fluida pentru utilizatori. Procesul de testare este iterativ si continuu, cu ajustari periodice pentru mentinerea calitatii produsului final.

