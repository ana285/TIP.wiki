<h1><i>Aplicație web - Restaurant Revenue</h1></i>
<hr>
<br/>
[[https://github.com/ana285/TIP/blob/master/SW/WebContent/images/FourSeasonFourCountries.jpg|alt=Coperta]]
<br/>
<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;În vederea realizării aplicației web, au fost făcute nouă pagini :<br/>
•	<i>pagina principală</i> - conţine cele mai "proaspete" noutăţi şi cele mai apreciate preparate din cele patru bucătării;<br/>
•	<i>pagina de autentificare</i> – permite logarea utilizatorilor pe baza completării unui scurt formular<br/>
•	<i>pagina de înregistrare</i> – permite crearea unui cont nou pe baza completării unor câmpuri specifice<br/>
•	<i>pagina de contact</i> - conţine datele utilizatorilor, adresele si numerele de contact ale restaurantului<br/>
•	<i>patru pagini cu bucătăriile specifice - italiană, mexicană, grecească, franțuzească </i>- conţine produsele alături de ingredientele necesare preparării lor, iar printr-o apăsare simplă de buton, acesta le poate adăuga în coş;<br/>
 •	<i>pagina de lansare a comenzii</i> – conţine produsele pe care utilizatorul le-a adăugat în coş şi pe care le poate comanda.<br/><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Pe partea de <b>front-end</b>, s-au utilizat următoarele tehnologii:<br/>
•	<b>HTML</b> – folosit ca structură de bază a paginilor;<br/>
•	<b>CSS</b> – folosit pentru stilizarea paginilor;<br/>
•	<b>CSS</b> – folosit pentru stilizarea paginilor;<br/>
•	<b>JAVASCRIPT</b> – folosit pentru crearea de efecte animate;<br/>
•	<b>JQUERY</b> – folosit de asemenea în realizarea efectelor animate;<br/>
•	<b>AJAX</b> – folosit pentru transmiterea datelor în format XML;<br/><br/>

<h2>STRUCTURĂ SITE</h2><br/>
•	Pagina principală <i>Home</i>, care conţine noutăţi şi cele mai apreciate preparate ale clienţilor;<br/>
•	Pagina <i>Log In</i>, pentru autentificare;<br/>
•	Pagina <i>Sign Up</i>, pentru crearea unui nou cont;<br/>
•	Pagina <i>My Account</i>, care conţine datele utilizatorului, adrese de contact si numerele de telefon ale restaurantului, pentru eventuale sugestii sau reclamaţii;
•	Paginile cu cele patru bucătării - <i>French Kitchen, Greek Kitchen, Italian Kitchen, Mexican Kitchen</i> - conţine produse specifice celor patru ţări;<br/>
 •	Pagina de lansare a comenzii <i>My Cart </i> – conţine produsele adăugate în coş de către utilizator.<br/><br/>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;În ceea ce privește <b>back-end-ul</b>, s-a realizat funcționalitatea corespondentă autentificării și logării cât și administrarea bazei de date. Datele introduse de utilizator în formularul de autentificare sunt stocate în baza de date, iar mai apoi acesta își poate accesa contul pe baza emailului și a parolei. În interiorul bazei de date, parola este encriptată astfel nicio scurgere de informații nu va face contul utilizatorului accesibil unei persoane rău intenționate ce nu cunoaște parola.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Comunicarea a fost posibilă prin intermediul Serverului Web și a Serverului de Servicii Web. Cel dintâi a preluat datele de la utilizator (în Servlet) și a trimis în format XML informația Serverului de Servicii Web. Acesta a apelat prin intermediul unei instanțe de <i>DBManager</i> funcțiile ce accesează baza de date și astfel datele au fost inserate/preluate din baza de date.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S-au folosit sesiuni pentru monitorizarea logărilor și pentru schimbarea interfeței în funcție de statutul utilizatorului site-ului. Dacă utilizatorul nu este logat acesta are posibilitatea de a accesa paginile <i>Register</i> si <i>Log In</i>. În momentul în care acesta s-a logat cu un cont valid are ca opțiuni vizitarea paginilor de <i>My Cart</i>, <i>My Acount</i> și <i>Log Out</i>. Pagina <i>My Cart</i> va permite în viitor vizualizarea produselor alese și a comenzilor anterioare, cât și ștergerea produselor pe care nu mai sunt dorite. Pagina <i>My Acount</i> afișează informațiile de cont ale utilizatorului și informații de contact iar pagina <i>Log Out</i> șterge sesiunea respective de logare și aduce utilizatorul în stadiul de vizitator și nu de cumpărător.
În plus, s-a realizat funcționalitatea pentru schimbarea parolei sau a adresei de livrare și pentru cazul în care utilizatorul a uitat parola și dorește să își acceseze contul. După plasarea unei comenzi, utilizatorul primește un email de confirmare a comenzii.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;În final, am obținut un site ușor de utilizat și atrăgător pentru utilizatorii iubitori de mâncare de calitate superioară.<br/>





