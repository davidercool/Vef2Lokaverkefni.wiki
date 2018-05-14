# Tæknileg atriði
### Data structure
* Gagnaklasar

  Öll gögn sem við geymdum voru aðalega skilgreind sem þrír klasar:
  * ##### Page
      Skilgreining á upplýsingum um Wikipedia síður
  * ##### User
      Skilgreining á upplýsingum um notendur síðunnar
  * ##### Submission
      Skilgreining á upplýsingum um submissions (translations) af Page klasanum
* #### Handler

  Handler er nafn klasans sem að sér um öll gögnin í verkefninu og er það í honum þar sem að svona 30% af öllum python kóða í verkefninu situr, klasinn hefur nothæf föll eins og:
    * ##### evaluated_users()
        Skilar lista af öllum skráðum notendum.
    * ##### evaluated_pages()
        Skilar lista af öllum skráðum pages
    * ##### evaluated_submissions()
        Skilar lista af öllum submissions (translations)
    * ##### add_user()
        Bættir við notanda
    * ##### get_user()
        Sækir notanda
    * ##### edit_user()
        Edit-ar notanda
    * ##### remove_user()
        Eyðir notanda
    * ##### add_page()
        Bætir við page
    * ##### get_page()
        Sækir page
    * ##### edit_page()
        Edit-ar page
    * ##### add_submission()
        Bætir submission (translation)
    * ##### get_submission()
        Sækir submission (translation)
    * ##### etc...
    
  Handler klasinn hagar sér eins og milliliður á milli notandans og raw json skránna þar sem að í hvert skipti sem að hann sækir og tekur við gögnum þá er hann að lesa og skrá í json skrárnar.