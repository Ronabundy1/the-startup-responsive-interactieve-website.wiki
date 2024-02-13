# Verslag: Ontwikkeling van de Caelor-website

## 1. Inleiding
Het doel van dit project was om een website te ontwikkelen voor Caelor, een bedrijf dat gespecialiseerd is in het ontwikkelen van apps voor Atlassian Cloud. De website moest een professionele uitstraling hebben en gebruiksvriendelijk zijn voor potentiële klanten. Hier laat ik mijn werkwijze zien hoe ik dit gebouwd heb.

## 2. HTML-structuur
Voor de HTML-structuur heb ik gekozen voor een opzet met een header, main en footer. De header bevat het logo en de navigatie, terwijl de main sectie de belangrijkste inhoud van de website bevat, zoals de slider met productinformatie en de sectie over onze services. De footer bevat contactinformatie en links naar belangrijke pagina's.

````html
<!DOCTYPE html>
<html lang="Nl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Caelor</title>
  <link rel="stylesheet" href="styles/style.css">
  <script src="script/main.js"></script>
</head>
<body>
  <header>
    <!-- Your header content here -->
  </header>
  <main>
    <!-- Your main content here -->
  </main>
  <footer>
    <!-- Your footer content here -->
  </footer>
</body>
</html>
````


## 3. CSS-styling
Ik heb CSS gebruikt om de visuele presentatie van de website vorm te geven. Ik heb gebruik gemaakt van variabelen voor kleuren en lay-out om consistentie in mijn ontwerp in te brengen. Daarnaast heb ik mediaqueries toegepast voor een responsief ontwerp, zodat de website er goed uitziet op verschillende schermformaten.

```:root {
  --primary-color: #121212;
  --Primary-color-Light: #ffffff;
  --secondary-color: #0000ff;
  --grey-i: #fafafa;
  --grey-ii: #F1F4F4;
  --grey-iii: #E7ECED;
  --grey-iv: #282e30;
  --grey-vi: #171717;
  --error-color: #751500;
  --success-color: #006049;
  --solar-orange: #ff7300;
  --grid-columns-desktop: 12;
  --grid-rows-desktop: 6;
  --grid-columns-mobile: 6;
  --grid-rows-mobile: 6;
  --headline-font: 'PP Formula', sans-serif;
  --headline-font-weight: medium;
  --headline-font-size: 80px;
  --body-copy-font: 'PP Formula', sans-serif;
  --body-copy-font-weight: medium;
  --body-copy-font-size: 20px;
  --body-copy-line-height: 36px;
}
```



## 4. JavaScript-interactiviteit
JavaScript heb ik gebruikt om interactiviteit toe te voegen aan de website. Een van de belangrijkste functionaliteiten is de slider voor het tonen van verschillende inhoud op de startpagina. Ook heb ik JavaScript gebruikt om producten te filteren op categorie (Jira of Confluence) op de productenpagina.
Ik had hiermee wel wat problemen met de styling en positioneren hiervan

```javascript


document.addEventListener("DOMContentLoaded", function () {
    const slider = document.getElementById("slider");
    const slides = document.querySelector(".slides");
    const slideWidth = document.querySelector(".slide").offsetWidth;
    const slideCount = document.querySelectorAll(".slide").length;
    let currentSlide = 0;
  
    function updateSlider() {
      slides.style.transform = `translateX(-${currentSlide * slideWidth}px)`;
    }
  
    function setActiveSlideButton() {
      const buttons = document.querySelectorAll("#slider-controls li");
      buttons.forEach((button, index) => {
        button.classList.toggle("active-slide", index === currentSlide);
      });
    }
  
    function nextSlide() {
      currentSlide = (currentSlide + 1) % slideCount;
      updateSlider();
      setActiveSlideButton();
    }
  
    function prevSlide() {
      currentSlide = (currentSlide - 1 + slideCount) % slideCount;
      updateSlider();
      setActiveSlideButton();
    }
  
    // Set automatic transition every 5 seconds
    setInterval(nextSlide, 5000);
  });
  

function showJiraProducts() {
  document.querySelectorAll('.product-slider__item').forEach(item => {
    item.classList.add('hidden');
    item.classList.remove('visible');
  });

  document.querySelectorAll('.product-slider__item.jira').forEach(item => {
    item.classList.remove('hidden');
    setTimeout(() => item.classList.add('visible'), 10);
  });
}

function showConfluenceProducts() {
  document.querySelectorAll('.product-slider__item').forEach(item => {
    item.classList.add('hidden');
    item.classList.remove('visible');
  });

  document.querySelectorAll('.product-slider__item.confluence').forEach(item => {
    item.classList.remove('hidden');
    setTimeout(() => item.classList.add('visible'), 10);
  });
}

function showAllProducts() {
  document.querySelectorAll('.product-slider__item').forEach(item => {
    item.classList.remove('hidden');
    setTimeout(() => item.classList.add('visible'), 10);
  });
}
```



## 5. Ontwikkelingsproces
Een uitdaging die ik ben tegengekomen was het werkend krijgen van mijn productslider omdat bij het plaatsen van paragrafen ervoor dat de slider items minder aantrekkelijk waren op de site. Homepage is verder wel gelukt


## 6. Conclusie
In dit project heb ik mijn vaardigheden op het gebied van webontwikkeling kunnen toepassen en verder ontwikkelen. Het was een leerzame ervaring waarbij ik heb geleerd hoe ik een homepage kan ontwikkelen die voldoet aan de nieuwe huistijl van Caelor.




