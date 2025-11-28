# MARKDOWN.md

---

## TOC

- [HEADER](#header)
- [Texte formatieren](#text)
	- [Font-Formate](#format)
	- [Hoch-/Tief-Stellen von Texten](#sub)
- [Links](#links)
- [Anker](#anker)
	- [Anker definieren](#anker-definieren)
	- [Text auf Anker verlinken](#anker-link)
	- [Inhaltsverzeichnis erstellen](#inhalt)
- [Listen](#listen)
- [Tabellen](#tabellen)
- [Code](#code)
- [Zitieren](#zitieren) (in REX auch Hinweise)
- [Bilder](#images)


---


<a name="header"></a>
## HEADER

- Hearder_1
`# Header_1`
# Header_1

- Header_2
`## Header_2`
## Hearder_2

- Header_6
`###### Header_6`
###### Header_6

> Anker für Überschriften definieren: [Anker definieren](#anker)

&uarr; [zurück zur Übersicht](#top)


---


<a name="text"></a>
## Texte 

<a name="format"></a>
### Formatieren
- Standard-Text.
```
Standard-Text.
```
Standard-Text.

- **fettgedrucktes**
```markdown
**fettgedrucktes**
```
**fettgedrucktes**

- _kursiv_
```
_kursiv_
```
_kursiv_

- Fett & kursiv **_natürlich_**.
```markdown
Fett & kursiv **_natürlich_** 
```
Fett & kursiv **_natürlich_** 

<small>klein setzen. Quellen & Fußnoten.</small> | `<small>klein setzen. Quellen & Fußnoten.</small>` |


<a name="sup"></a>
### Hochstellen

- hochgestellte Anmerkung<sup>1</sup>.

```markdown
hochgestellte Anmerkung<sup>1</sup>.
```
hochgestellte Anmerkung<sup>1</sup>.

- [Hilfe?](help_where.md) <sup><b>(...soon)</b></sup>

```markdown
[Hilfe?](help_where.md) <sup><b>(...soon)</b></sup>
```

[Hilfe?](help_where.md) <sup><b>(...soon)</b></sup>

- >	funktioniert mit Aufzählungen im Fließtext (nicht innerhalb von Tabellen).
```
>	funktioniert mit Aufzählungen im Fließtext (nicht innerhalb von 		Tabellen).
```
> funktioniert mit Aufzählungen im Fließtext (nicht innerhalb von Tabellen).

<a name="sub"></a>
### Tiefstellen
- tiefstellen H<sub>2</sub>O.
`<sub>2</sub>`
```markdown
tiefstellen H<sub>2</sub>O.
```


&uarr; [zurück zur Übersicht](#top)


---


<a name="links"></a>
## Links
- verlinkte Text [eckige Klammern], Link dahinter (runden Klammern:)
`[Linktext](markdown-datei.md)`
```markdown
[Linktext](markdown-datei.md)
```
[Linktext](markdown-datei.md)

&uarr; [zurück zur Übersicht](#top)


---


<a name="anker"></a>
## Anker-Links

<a name="anker-definieren"></a>
### Definieren des Ankers 

= Zuordnen eines Namens und Links z. B. zur Überschrift
Achtung: 
- das erste Zeichen _muss_ ein Kleinbuchstabe sein. 
- Keine Sonderzeichen oder Leerzeichen! 
- Groß- und Kleinschreibung ist relevant.

#### Ausgabe: Sprunganker (Zielpunkt für den Link)

<a name="anker-zur-ueberschrift"></a>

##### Überschrift

#### Eingabe: Sprunganker definieren

```markdown
<a name="anker-zur-ueberschrift"></a>
##### Überschrift
```


<a name="anker-link"></a>
### Sprunganker als Link setzen.
`[Text Anker gelinkt](#anker)`

```markdown
[Text Anker gelinkt](#anker)
```
[Text Anker gelinkt](#anker)

---

<a name="inhalt"></a>

### Inhaltsverzeichnis erstellen

> Definieren, wohin der Link springen soll: siehe [Anker definieren](#anker)

#### Eingabe
	- [Einleitung](#einleitung)
	- [Hauptteil](#hauptteil)
		- [Thema 1](#thema1)
		- [Thema 2](#thema2)
		- [Thema 3](#thema3)	
	- [Schluß](#schluss)

#### Ausgabe
- [Einleitung](#einleitung)
- [Hauptteil](#hauptteil)
	- [Thema 1](#thema1)
	- [Thema 2](#thema2)
	- [Thema 3](#thema3)	
- [Schluß](#schluss)


&uarr; [zurück zur Übersicht](#top)


<a name="listen"></a>
## Listen

### Unnumerierte Listen
`- punkt 1`
```markdown
- punkt 1
```
- punkt 1

### Numerierte Listen 
> Wichtig 1 mit Punkt, oder ordentlich durchnumeriert.

`1. punkt 1`

```markdown
1. punkt 1
```
1. punkt 1

&uarr; [zurück zur Übersicht](#top)


---


<a name="tabellen"></a>
## Tabellen
 #### Eingabe
```
| Alt                  | Neu                    |
| -------------------- | ---------------------- |
| `$REX['SERVERNAME']` | `rex::getServername()` |
```

 #### Ausgabe 
| Alt                  | Neu                    |
| -------------------- | ---------------------- |
| `$REX['SERVERNAME']` | `rex::getServername()` |

&uarr; [zurück zur Übersicht](#top)


---


<a name="code"></a>
## Code

#### Code Inline

#### Ausgabe 

Code `normal` mit Backticks.


#### Eingabe

	Code `normal` mit Backticks.


### Code Block


#### Ausgabe = Eingabe

    <?php
    	// Code mit Tabs eingerückt.
    	$article = rex_article::get();
    ?>






&uarr; [zurück zur Übersicht](#top)



<a name="zitieren"></a>
## Zitieren

### Zitat

#### Ausgabe

> **"Weit hinten, hinter den Wortbergen."**
> Blindtextgenerator Wortberge 
> <small>Quelle: [www.blindtextgenerator.de](http://www.blindtextgenerator.de)</small>


#### Eingabe

	> **"Weit hinten, hinter den Wortbergen."**
	> Blindtextgenerator Wortberge 
	> <small>Quelle: [www.blindtextgenerator.de](http://www.blindtextgenerator.de)</small>



### Hinweis

Im Rahmen der REDAXO-Doku wird das markdown für Zitate auch für Hinweise empfohlen.

#### Ausgabe 

> **Hinweis:** Aliquam arcu lectus.


#### Eingabe

    > **Hinweis:** Aliquam arcu lectus.



&uarr; [zurück zur Übersicht](#top)



<a name="images"></a>
## Bilder

 #### Ausgabe

![FriendsOfREDAXO](assets/for.png)


 #### Eingabe

	&#33;&#91;FriendsOfREDAXO&#93;&#40;assets/for.png&#41;
	
	![FriendsOfREDAXO](assets/for.png)



&uarr; [zurück zur Übersicht](#top)
