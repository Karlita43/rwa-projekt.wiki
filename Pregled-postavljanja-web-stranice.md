# Najvažnije naredbe
Tu se spremaju naredbe za pokretanje front i backend djela stranice i samo setupanje stranice

### Za pokretanje stranice:
Uz to da treba preuzeti kod, treba u **terminalu od PC** instalirati NODE.js: 

`winget install OpenJS.NodeJS --version 22.0.0`

***

Provjeri da ti rade node i npm: 

`node -v `
`npm -v `


Za instalaciju node_modules treba ići u mapu rwa i od tamo:

`npm install `
`npm run dev `


***
## BACKEND
Za instalaciju XAMPP treba na toj stranici instalirati paket:
https://sourceforge.net/projects/xampp/ 

Potrebno je i instalirati compose koji se može instalirati na ovoj stranici: https://getcomposer.org/download/, **važno je da se instalira u istoj mapi gdje je i XAMPP**
za provjeru ako je instaliran `composer -v` 

### Za pokretanje backend treba uć u mapu backend, i pokrenuti ovu komandu: 
`cd C:\Users\Korisnik\Desktop\RWA\Backend`

`php artisan serve `


ako ti neće raditi: 
1. Otvori Start i upiši: „Varijable okoline“ ili “Environment Variables”
Klikni: Uredi varijable okoline sustava
2. U prozoru klikni:
Varijable okoline…

3. U donjem dijelu („Varijable sustava“) nađi:

Path
i klikni Uredi (znači na slici onaj prozor s imenom nova varijabla sustava je kriva, u drugom prozoru pod nazivom varijable okruženja u sustavske varijable piše path gdje treba kliknuti na to i stisnuti uredi)

<img width="2048" height="1279" alt="image" src="https://github.com/user-attachments/assets/a2605dd9-ae80-4cdb-803e-40c2d6e9a382" />

4. Klikni Novo i dodaj ovu putanju:
C:\xampp\php

5. Klikni U redu → U redu → U redu
6. JAKO VAŽNO:

Zatvori PowerShell i otvori ga ponovo i pokušaj ponovo s naredbom od prije.

Ako je sve ok treba se pojaviti poveznica za server.


## Baza podataka
Otvori xampp ii pokreni Apache i MySQL klikom na start

Potom u terminalu treba se poozicionirati u backend te pokrenuti: `php artisan migrate`
Pristup bazi podataka može se na ovoj stranici : *localhost/phpmyadmin*


 
***

Dalje što treba je sanctum i laravel 11 .... ipak ... neznam ni sama više, a ni chat gpt