# Sviluppo di un'applicazione mobile in ambito pediatrico non sanitario
 
Tesi di laurea triennale in Informatica, Università degli Studi di Padova, A.A. 2025-2026.
 
- **Laureando:** Alessandro Mazzariol
- **Relatrice:** Prof.ssa Ombretta Gaggi
- **Azienda:** [Wavelop SRL](https://wavelop.com/)
- **Tutor aziendale:** Matteo Granzotto
 
## Il progetto
 
La tesi descrive lo stage di circa 300 ore svolto in Wavelop. L'obiettivo era sviluppare un'applicazione mobile multipiattaforma (iOS e Android) con cui un genitore può:
 
- misurare la lunghezza del piede del proprio bambino tramite lo schermo dello smartphone;
- consultare lo storico delle misurazioni.
 
Tra le evoluzioni previste ci sono un diario di crescita e la raccomandazione della taglia di calzature per l'infanzia.
 
## Tecnologie e metodo
 
- **App:** Flutter
- **Backend:** Node.js con Fastify
- **Autenticazione:** Auth0
- **Metodo di lavoro:** sprint settimanali e Test-Driven Development
 
## Compilare la tesi
 
Il documento è scritto in [Typst](https://typst.app/docs/).
 
```sh
typst compile thesis.typ thesis.pdf --pdf-standard a-3b
```
 
Per ricompilare automaticamente a ogni modifica:
 
```sh
typst watch thesis.typ
```
 
A ogni push o pull request su `main`, GitHub Actions esegue il controllo ortografico e compila il PDF. Dopo un push su `main` lo pubblica anche su GitHub Pages.
 
## Struttura
 
| Percorso | Contenuto |
| --- | --- |
| `chapters/` | Capitoli |
| `preface/` | Frontespizio, sommario, ringraziamenti, indice |
| `appendix/` | Glossario e bibliografia |
| `config/` | Dati e stile del documento |
| `specs/` | Obiettivi, requisiti, casi d'uso e test |
 
## Crediti
 
Basata sul [template Typst di tlazzarin](https://github.com/tlazzarin/thesis-template), a sua volta derivato dal [template di eliapasquali](https://github.com/eliapasquali/typst-thesis-template).
 
