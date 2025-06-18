# Namestitev - lokalno okolje

## 1. Kloniranje repozitorija:

```bash
git clone https://github.com/milovanovicfilip/ecopin.git
```

## 2. Web aplikacija

### Backend:

Odpri terminal in pojdi v mapo `backend`:

```bash
cd /spletno/backend
npm install
npm start
```

### Frontend:

Odpri nov terminal in pojdi v mapo `frontend`:

```bash
cd /spletno/frontend
npm install
npm start
```

Frontend bo dostopen na `http://localhost:3000`, backend pa na `http://localhost:5000`.

## 3. Namizna aplikacija

Odpri mapo `desktop-app` v urejevalniku, kot je, recimo, IntelliJ IDEA.

1. Poišči datoteko `GUI.kt`.
2. Zaženi aplikacijo z gumbom "Run" ali ustreznim ukazom v IDE-ju.

## 4. Prijava v sistem

Ob prvem obisku spletne strani bo uporabnik preusmerjen na stran za prijavo. Tukaj se uporabnik lahko prijavi, če že ima svoj račun. Lahko pa klikne na link za stran za registracijo, kjer potem lahko ustvari novi račun, ter vnese svoje podatke, ki bo uporabljal za prijavo. Naša spletna aplikacija tudi podpira avtentikacijo preko Google računa, kar pomeni da uporabnik lahko uporablja obstoječi Google račun za single sign on (SSO) prijavo in registracijo.