# Cours jQuery de base
## Historique
jQuery est une bibliothèque Javascript libre et multiplateforme créée pour faciliter l'écriture de scripts côté client dans le code HTML des pages web2. La première version est lancée en janvier 2006 par John Resig.
La bibliothèque contient notamment les fonctionnalités suivantes :
* parcours et modification du DOM (y compris le support des sélecteurs CSS 1 à 3)
* événements
* effets visuels et animations
* manipulations des feuilles de style en cascade (ajout/suppression des classes, d'attributs).

***

Depuis sa création en 2006 et notamment à cause de la complexification croissante des interfaces Web, jQuery a connu un large succès auprès des développeurs Web et son apprentissage est aujourd'hui un des fondamentaux de la formation aux technologies du Web. Il est à l'heure actuelle la librairie front-end la plus utilisée au monde (plus de la moitié des sites Internet en ligne intègrent jQuery).

***
Pour bénéficier des possibilités de jQuery il est impératif d'intégrer dans vos pages le cdn(Contenent Delavery Network). Comme dans l'exemple ci-dessous.
```
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>

//créer une fonction pour préparer le dom
$(document).ready(function(){})

//on peut aussi implifier le code
$(function(){});

//et puis commencer à parcourir le Dom pour changer quelque propriété css dans les balise html
//code complet
	$(function(){
		$('header').children().css({"color":"red"});
		
		console.log($('body').children());
		console.log($('body').next().children().css("color","red"));
		console.log($('p').children().css({'color':'#ccc'}).text());
		$('<span>').appendTo('p');
		$('span').text(" Ici commence le span");
			
			
		console.log($('h1').children().css('color','green'));
		var el=$('h1');
		el.css('display','none');
                
                //event
		$('html').on('click',function(){
		el.delay(1000).slideToggle();
				

	});


});
```
