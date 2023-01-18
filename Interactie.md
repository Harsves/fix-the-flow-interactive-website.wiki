Ik heb de back to top button interactief gemaakt. 

Voor de back to top button heb ik gekozen om ook javascript te gebruiken. Met alleen HTML CSS zie je de # in de zoekbalk en ik wilde dat niet en nu komt de button tevoorschijn als je naar beneden scrolled. Ik heb doormiddel van een pageYOffset aangegeven dat als een gebruiker naar beneden gaat dat de button tevoorschijn komt. Als hij weer boven aan de pagina is verdwijnt de button. Als je op de knop klikt dan activeert de scollTo en doormiddel van een smooth scroll in de html scrolled de browser naar boven.

``
const toTop = document.querySelector(".to-top");

window.addEventListener("scroll", () => {
  if (window.pageYOffset > 100) {
    toTop.classList.add("to-top-active");
  } else {
    toTop.classList.remove("to-top-active");
  }
})

function topFunction() { window.scrollTo(0, 0); 
}

const headerShadow = document.querySelector('header')

window.addEventListener('scroll', () => {
  if (window.pageYOffset > 100) {
    headerShadow.classList.add("headershadow");
  } else {
    headerShadow.classList.remove("headershadow");
  }
})
``