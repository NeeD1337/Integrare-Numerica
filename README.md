# Proiect Python – Integrare Numerică cu Interfață Grafică și Animații

##  Tema proiectului

Acest proiect implementează o aplicație cu interfață grafică (Tkinter) pentru calculul numeric al integralei unei funcții definite pe un interval dat. Utilizatorul poate introduce funcția simbolic, poate selecta metoda dorită de integrare și poate vizualiza atât graficul funcției, cât și modul de aproximare sub formă de animație. De asemenea, aplicația compară valoarea numerică aproximată cu valoarea exactă a integralei, afișând și eroarea absolută.

---

##  Funcționalități implementate

- Introducerea funcției de integrat (`f(x)`) în format simbolic, cu suport pentru funcții matematice uzuale (`sin`, `cos`, `exp`, `log`, etc.)
- Introducerea intervalului de integrare `[a, b]` și a numărului de subintervale `n` (acolo unde este cazul)
- Alegerea metodei de integrare dintre:
  - Dreptunghiuri
  - Trapez
  - Trapez Compozit
  - Simpson
  - Simpson Compozit
  - Gauss-Legendre
  - Gauss-Chebyshev
- Validarea tuturor datelor introduse și afișarea de mesaje de eroare clare
- Calculul integralei folosind metoda aleasă
- Afișarea rezultatului numeric și a erorii absolute față de valoarea exactă (calculată cu `scipy.integrate.quad`)
- Reprezentarea grafică a funcției și a metodei de integrare prin animație
- Salvarea animației în format `.gif` pe Desktop

---

##  Interfață grafică (GUI)

Aplicația folosește biblioteca `tkinter` pentru a crea o interfață intuitivă, cu:
- câmpuri de introducere pentru funcție, a, b și n
- buton de calcul
- opțiuni pentru alegerea metodei de integrare
- afișarea rezultatelor (valoare aproximată, eroare)
- animație interactivă cu salvare opțională

---

##  Metode de integrare numerică implementate

1. **Dreptunghiuri** – folosește valoarea funcției la mijlocul fiecărui subinterval
2. **Trapez** – o aproximare simplă pe baza capetelor intervalului
3. **Trapez Compozit** – împarte intervalul în n subintervale și aplică regula trapezului pentru fiecare
4. **Simpson** – folosește o parabolă care trece prin 3 puncte (necesită n par)
5. **Simpson Compozit** – aplică regula lui Simpson pe fiecare pereche de subintervale
6. **Gauss-Legendre** – aplică cuadratura Gauss-Legendre cu n noduri
7. **Gauss-Chebyshev** – folosește noduri și greutăți specifice pentru funcții ponderate

---

##  Tehnologii folosite

- **Python 3**
- `Tkinter` – interfață grafică
- `Matplotlib` – grafică și animație
- `NumPy` – calcul numeric
- `SciPy` – integrare exactă
- `SymPy` – interpretare și evaluare expresii matematice simbolice

---

##  Exemple de funcții suportate

- `sin(x)`, `cos(x)`, `tan(x)`
- `exp(x)`, `sqrt(x)`
- `x**2 + 3*x + 1`, `e**x`, `pi * x`

---

##  Salvare animație

Animația se poate salva apăsând pe butonul **"Salvează Animația"**, în format `.gif`, direct pe Desktop-ul utilizatorului.

---

##  Cum se rulează aplicația

1. Asigură-te că ai instalat Python 3.
2. Rulează fișierul principal `.py`.
3. La prima rulare, aplicația va instala automat toate pachetele necesare (dacă nu sunt deja instalate).
4. Introdu funcția și valorile dorite, selectează metoda și apasă pe **"Calculează Integrala"**.
5. Opțional, poți salva animația.

---

##  Observații

- Pentru metoda Simpson (simplă și compozită), este obligatoriu ca `n` să fie **par**.
- Programul semnalează erorile de introducere (ex: funcție invalidă, valori numerice greșite etc.).
- Interfața și mesajele sunt complet în limba română.

---

##  Contributiile fiecaruia

Pană Sergiu-René

A implementat sistemul de verificare și instalare automată a dependințelor la prima rulare. Dacă fișierul requirements_installed.txt nu există, se rulează comanda pip install -r requirements.txt și se marchează că pachetele au fost instalate. Acest mecanism asigură că aplicația pornește cu toate bibliotecile necesare fără intervenție manuală.
A creat și configurat fereastra principală a aplicației folosind Tk(), inclusiv titlul acesteia („Integrare numerică”).
A dezvoltat funcția principală resolve(), care:
Preia funcția introdusă de utilizator și o transformă în expresie simbolică folosind sympy.sympify
Verifică dacă funcția depinde de variabila x
Convertește expresia într-o funcție numerică utilizabilă cu NumPy (lambdify)
Validează toate datele introduse în interfață: capetele intervalului [a, b], numărul de subintervale n
Apelează metoda de integrare selectată de utilizator
Calculează valoarea exactă a integralei folosind scipy.integrate.quad
Afișează rezultatul și eroarea în interfața grafică
Apelează funcția de animație pentru vizualizarea metodei
A implementat metoda de integrare Gauss-Chebyshev, care utilizează noduri și greutăți corespunzătoare formulei specifice de cuadratură pe baza rădăcinilor polinomilor Chebyshev:
  - Calculează nodurile ca valori cos((2k - 1)π / 2n)
  - Transformă nodurile în intervalul [a, b]
  - Evaluează suma ponderată a funcției folosind formula specifică cu greutăți π/n
A implementat metoda de integrare Simpson Compozit
A contribuit la partea de animație din plot_graph():
A implementat animația pentru metoda Gauss-Chebyshev, unde fiecare punct este desenat vertical ca o linie roșie corespunzătoare contribuției nodului
A implementat animația pentru metoda Simpson Compozit, desenând parabole care trec prin fiecare grup de 3 puncte consecutive (metoda clasică a lui Simpson 1/3)
A adăugat funcționalitatea de salvare a animației în format .gif, pe Desktop-ul utilizatorului

--------

Lică Ioana

A implementat calculul erorii absolute dintre valoarea aproximativă a integralei și valoarea exactă, folosind rezultatul numeric returnat de metodele de integrare și integrarea exactă cu quad. Eroarea este afișată în interfața grafică pentru a oferi utilizatorului o măsură clară a preciziei metodei alese.
A creat și implementat funcția plot_graph, responsabilă de:
- ștergerea graficului anterior (dacă există),
- crearea unui nou cadru grafic în fereastra principală,
- inițializarea figurii și a axelor pentru desenare,
- trasarea funcției introduse de utilizator pe întregul interval de integrare,
- configurarea animației corespunzătoare metodei selectate.
A implementat animația pas cu pas a metodelor de integrare, în funcția update(...), astfel:
Pentru metoda Dreptunghiuri, desenează dreptunghiurile centrate pe mijlocul fiecărui subinterval.
Pentru metoda Trapez, construiește trapeze între valorile funcției în capetele subintervalelor.
Pentru metoda Simpson, trasează parabole care trec prin câte trei puncte consecutive.
Pentru metoda Trapez Compozit, afișează trapeze pentru toate subintervalele.
A implementat următoarele metode de integrare numerică:
- Dreptunghiuri
- Trapez
- Simpson
- Trapez Compozit
Fiecare dintre aceste metode returnează atât valoarea aproximativă a integralei, cât și punctele necesare pentru animație (x și y), care sunt folosite în vizualizarea grafică.

---------

Velula Altan

A implementat interfața grafică de introducere a datelor, utilizând biblioteca Tkinter. Aceasta include:
câmpurile pentru introducerea funcției de integrat, a capetelor intervalului [a, b] și a numărului de subintervale n,
grupul de opțiuni (radio buttons) pentru alegerea metodei de integrare numerice dintre cele disponibile,
butonul pentru declanșarea calculului integralei,
afișarea rezultatului integralei și a erorii corespunzătoare.
A implementat metoda de integrare numerică Gauss-Legendre, care presupune:
construirea unei matrice tridiagonale pe baza coeficienților beta,
calculul valorilor proprii și vectorilor proprii ai acestei matrice,
determinarea nodurilor și greutăților specifice cuadraturii Gauss-Legendre,
transformarea nodurilor în intervalul dorit și aplicarea formulei de integrare.
A contribuit la partea de animație din grafic, implementând logica de afișare a nodurilor și valorilor funcției specifice metodei Gauss-Legendre. În animație, aceste puncte sunt evidențiate cu linii verticale roșii, corespunzătoare fiecărui punct de integrare și contribuției sale la rezultatul total.
