
<h1><i>Aplicație desktop - Restaurant Revenue</h1></i>
<hr>
<br/>

[[https://github.com/ana285/TIP/blob/master/SW/WebContent/images/Coperta1.jpg|alt=Coperta]] 
<br/><br/>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;În vederea realizării aplicaţiei Desktop, au fost realizate nouă pagini: <br/>
 •	pagina principală - conţine cele mai un colaj al celor mai apreciate preparate din cele patru bucătării;<br/>
 •	pagina de autentificare – permite logarea utilizatorilor pe baza completării unui scurt formular;<br/>
 •	pagina de înregistrare – permite crearea unui cont nou pe baza completării unor câmpuri specifice;<br/>
 •	pagina de contact – conţine datele utilizatorilor;<br/>
 •	patru pagini cu bucătăriile specifice - italiană, mexicană, grecească, franțuzească - conţine produsele alături de ingredientele necesare preparării lor, iar printr-o apăsare simplă de buton, acesta le poate adăuga în coş;<br/>
 •	pagina de lansare a comenzii – conţine produsele pe care utilizatorul le-a adăugat în coş şi pe care le poate comanda.<br/><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Pe partea de <b>front-end</b>, s-au utilizat tehnologiile <b>Java Swing</b> și <b>Java AWT</b>. În ajutorul implementării interfeței grafice  (<b>GUI</b>), s-a utilizat mediul de dezvoltare NetBeans IDE care a permis ușurarea stilizării fiecărei componente în parte din cadrul unui Form.  Fiecare pagină din aplicație a presupus crearea unui Form separat.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Pe partea de <b>back-end</b>, aplicația desktop se conecteaza la serverul de servicii web creat anterior pentru aplicația web, astfel că, la fiecare eveniment din GUI ce necesită interogarea bazei de date, se realizează o conexiune cu serverul de servicii web. În urma primirii răspunsului de la acesta, se vor actualiza detaliile din interfața grafică sau datele existente în baza de date.<br/><br/>
<h2>STRUCTURĂ APLICAȚIE DESKTOP</h2><br/>
 •	Pagina principală, care conţine un colaj al celor mai apreciate preparate ale clienţilor;<br/>
 •	Pagina <i>My Account</i>, care conţine datele utilizatorului;<br/>
 •      Paginile <i>Sign Up</i> şi <i>Log In</i>, pentru crearea unui nou cont, respectiv autentificare;<br/>
 •	Paginile cu cele patru bucătării - <i>French Kitchen, Greek Kitchen, Italian Kitchen, Mexican Kitchen</i> - conţine produse specifice celor patru ţări;<br/>
 •	Pagina de lansare a comenzii – conţine produsele adăugate în coş de către utilizator.<br/>

 

