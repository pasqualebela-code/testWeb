# testWeb
progetto di gruppo



# 📘 Esercizio GitHub – Pagina Personale

Benvenuti! In questo esercizio ogni sviluppatore dovrà creare una **pagina HTML personale** e aggiungere un **link** alla pagina principale (`index.html`).  
Lo scopo è imparare a usare GitHub in modo collaborativo, con branch, commit e pull request.



## ✅ Obiettivo

- Creare una pagina `nome-cognome.html` con il proprio nome.
- Aggiungere un link alla propria pagina dentro `index.html`.
- Usare un branch personale e aprire una pull request.



## 🧭 Istruzioni passo per passo

### 1. Clona il repository (scarica il progetto sul tuo PC)

```bash
git clone https://github.com/<tuo-utente>/testWeb.git
cd testWeb
```



### 2. Crea un branch personale (lavora su un ramo separato) va fatto nel terminale del tuo computer

```bash
git checkout -b feature/nome-cognome
```

Esempio:
```bash
git checkout -b feature/luigi-petrossi
```



### 3. Crea la tua pagina HTML

Crea un file chiamato `nome-cognome.html` con questo contenuto(è un esempio puoi anche farlo diverso questo e aggiungere quello che vuoi):

```html
<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <title>Nome Cognome</title>
</head>
<body>
  <h1>Nome Cognome</h1>
  <p>Questa è la mia pagina personale per l’esercizio GitHub.</p>
</body>
</html>
```


### 4. Aggiungi il link in `index.html` 

Dentro la lista `<ul>` di `index.html`, aggiungi:

```html
<!-- Nome Cognome -->
<li><a href="nome-cognome.html">Nome Cognome</a></li>
```

⚠️ Importante: il link va **dentro la lista `<ul>`**.  
Mantieni l’ordine alfabetico per evitare conflitti.



### 5. Salva e fai commit (crea uno snapshot delle modifiche)

```bash
git add .
git commit -m "feat: aggiunta pagina personale Nome Cognome"
```

> Qui stai registrando le modifiche fatte (pagina + link) con un messaggio chiaro.



### 6. Push del branch (pubblica il tuo lavoro su GitHub)

```bash
git push -u origin feature/nome-cognome
```



### 7. Apri una Pull Request (chiedi di unire le modifiche su main)

- Vai su GitHub → il tuo repository `testWeb`
- Vedrai un messaggio “Compare & pull request” → clicca
- Scrivi titolo e descrizione (es. “Aggiunta pagina personale Nome Cognome”)
- Clicca “Create pull request”






Buon lavoro e buon commit a tutti 🚀



