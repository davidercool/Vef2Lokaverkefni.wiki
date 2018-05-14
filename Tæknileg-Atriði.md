# Tæknileg atriði
### Data structure
* #### Handler

  Handler er nafn klasans sem að sér um öll gögnin í verkefninu og er það í honum þar sem að svona 30% af öllum python kóða í verkefninu situr, klasinn hefur nothæf föll eins og:
    * ##### evaluated_users()
        Skilar lista of öllum skráðum notendum.
    * ##### evaluated_pages()
    * ##### evaluated_submissions()
    * ##### add_user()
    * ##### get_user()
    * ##### edit_user()
    * ##### remove_user()
    * ##### add_page()
    * ##### get_page()
    * ##### edit_page()
    * ##### add_submission()
    * ##### get_submission()
    * ##### etc...
    
  Handler klasinn hagar sér eins og milliliður á milli notandans og raw json skránna þar sem að í hvert skipti sem að hann sækir og tekur við gögnum þá er hann að lesa og skrá í json skrárnar.
* #### Page

  Page er nafn klasa sem að heldur utan um upplýsingar um wikipedia síður.
