# Assembler stuff

## Scratch registers
Som i Commodores programmeringsstandard använder vi registrena d0, d1, a0 samt a1 som scratch register. D.v.s. dom är inte garanterade att vara kvar i samma skick efter en funktion som dom var innan.

## Inparametrar
Inparametrar till en funktion börjar i botten och är data eller adress beroende på vad som skickas in. Så om man vill ha in två ints till sin funktion ska man använda d0 och d1. Vill man ha in en adress ska man använda a0

## Utparametrar
Som inparametrar, börja i botten och är vettig. d0 om man returnerar en int. a0 och a1 om man returnerar två adresser.