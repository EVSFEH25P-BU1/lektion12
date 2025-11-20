---
author: Lektion 12
date: MMMM dd, YYYY
paging: "%d / %d"
---

# Lektion 12

God dag!

## Dagens agenda

1. Frågor och repetition
2. Introduktion till SQL relationer & joins
3. Gruppövning
4. Eget arbete med handledning

---

# Hur sparas listor av saker i SQL-databaser?

En kolumn kan endast spara ett värde och inte flera som en array. Istället hanteras listor av saker med "relationer".

En relation bildas när en rad i en tabell har en länk till en annan rad, oftast i en annan tabell.

---

# Exempel relation: Människor <-> Husdjur

```md
humans:

| name   | age |
| ------ | --- |
| Bob    | 30  |
| Rachel | 27  |

pets:

| name    | owner  |
| ------- | ------ |
| Charlie | Bob    |
| Oskar   | Bob    |
| Nevad   | Rachel |
```

---

# Primary keys och foreign keys

En relation är en länk mellan två rader. För att skapa en länk så används primary keys och foreign keys.

**Primary key**: en identifierande kolumn. Den är självstående och är typiskt sätt en `SERIAL` eller `UUID`.

**Foreign key**: en refererande kolumn. Refererar till en primary key.

För att referera till en primary key har foreign keys alltid samma värde som en primary key. En primary key kan dock vara helt unik, och utan foreign key.

I exemplet med människor och husdjur är `humans:name` en primary key och `pets:owner` en foreign key.

---

# Typer av relationer

## One-to-One

En rad refererar till exakt en rad. Förekommer sällan.

## One-to-Many och Many-to-One

En rad refererar till flera (0-n) rader. One-to-Many och Many-to-One är samma sak från olika perspektiv.

Exempel: människor <-> husdjur, användare <-> kommentarer

## Many-to-Many

Flera rader refererar till flera rader. Om One-to-Many går åt båda hållen så är det Many-to-Many. Skapas med "junction" tabeller.

Exempel: användare <-> git repos, spelare <-> spel

---

# Many-to-Many exempel: Spelare <-> Spel

```md
players:
| id | name    |
| -- | ------- |
| 1  | Alice   |
| 2  | Bob     |
| 3  | Charlie |

games:
| id | title      |
| -- | ---------- |
| 1  | Minecraft  |
| 2  | Fortnite   |

player_games (junction table):
| player_id | game_id |
| --------- | ------- |
| 1         | 1       |
| 1         | 2       |
| 2         | 1       |
| 3         | 2       |
```

Alice spelar både Minecraft och Fortnite.
Minecraft spelas av både Alice och Bob.

---

# Skapa relationer i PostgreSQL

```sql
CREATE TABLE humans (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    age INTEGER
);

CREATE TABLE pets (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    owner_id INTEGER REFERENCES humans(id)
);
```

`REFERENCES` skapar en foreign key constraint som säkerställer att `owner_id` måste matcha ett existerande `humans.id`.

---

# Vad är en JOIN?

En JOIN kombinerar data från flera tabeller baserat på en relation.

Utan JOIN:
```sql
SELECT * FROM pets WHERE owner_id = 1;
```

Visar bara husdjur, inte ägarens info.

Med JOIN:
```sql
SELECT * FROM pets
JOIN humans ON pets.owner_id = humans.id;
```

Kombinerar data från både pets OCH humans i resultatet.

---

# INNER JOIN

Den vanligaste typen av join. Returnerar endast rader där det finns matchningar i BÅDA tabellerna.

```sql
SELECT humans.name, pets.name AS pet_name
FROM humans
INNER JOIN pets ON pets.owner_id = humans.id;
```

Resultat:
```md
| name   | pet_name |
| ------ | -------- |
| Bob    | Charlie  |
| Bob    | Oskar    |
| Rachel | Nevad    |
```

---

# LEFT JOIN

Returnerar ALLA rader från vänster tabell, även om det inte finns matchning i höger tabell.

```sql
SELECT humans.name, pets.name AS pet_name
FROM humans
LEFT JOIN pets ON pets.owner_id = humans.id;
```

Om Alice finns i humans men inte har husdjur:
```md
| name   | pet_name |
| ------ | -------- |
| Bob    | Charlie  |
| Bob    | Oskar    |
| Rachel | Nevad    |
| Alice  | NULL     |
```

---
# RIGHT JOIN och FULL JOIN

**RIGHT JOIN**: Alla rader från höger tabell, även utan matchning i vänster.

**FULL JOIN**: Alla rader från BÅDA tabellerna, även utan matchningar.

```sql
-- RIGHT JOIN
SELECT * FROM pets
RIGHT JOIN humans ON pets.owner_id = humans.id;

-- FULL JOIN
SELECT * FROM pets
FULL JOIN humans ON pets.owner_id = humans.id;
```

RIGHT JOIN används sällan (använd LEFT JOIN istället genom att byta ordning på tabellerna).

---

# Many-to-Many med junction-tabell

För att skapa en Many-to-Many relation behövs en mellanliggande tabell (junction table).

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE repos (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE user_repos (
    user_id INTEGER REFERENCES users(id),
    repo_id INTEGER REFERENCES repos(id),
    PRIMARY KEY (user_id, repo_id)
);
```

---

# JOIN med junction-tabell

För att hämta alla repos en användare har tillgång till:

```sql
SELECT users.name, repos.name AS repo_name
FROM users
JOIN user_repos ON users.id = user_repos.user_id
JOIN repos ON user_repos.repo_id = repos.id
WHERE users.name = 'Bob';
```

Man kan kedja flera JOINs för att navigera genom relationer.


---

# Sammanfattning

- Relationer länkar samman rader mellan tabeller
- Primary key = unik identifierare
- Foreign key = referens till primary key
- JOIN kombinerar data från flera tabeller
- INNER JOIN = endast matchningar
- LEFT JOIN = alla från vänster + matchningar
- Many-to-Many = kräver junction-tabell

---

# Gruppövning

Designa ett kontosystem för blogg-api:et. Nu skall man kunna:

- Registrera konton
- Logga in med kontot (görs per endpoint med namn + lösenord)
- Skapa inlägg som kopplas till kontot
- Radera sina egna inlägg

Börja med att designa de nya tabellerna som behövs. Vi kommer sedan prata om era lösningar. Om ni vill får ni också gärna börja skriva kod för att implementera dessa funktioner.
