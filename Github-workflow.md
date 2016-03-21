### Setup
Pridajte sa ku kolaborátorom (prihlásiš sa ako projektXP -> repozitár hra -> settings -> collaborators),  
alebo napíš Máriovi svoj github login

Naklonujte si repozitár: `git clone https://github.com/projektXP/hra.git`

### Workflow - keď pracujeme na samostatnom tasku
1. aktualizuješ si lokálnu kópiu mastera (`git checkout master, git pull`)
2. vytvoríš si vetvu (`git checkout -b <nazov>`)
3. robíš na svojej vetve - add, commit, push
4. ak chceš integrovať kód do mastera, rebasuj na mastera a oprav konflikty (aktualizuj si mastera + na tvojej branchi: `git commit, git checkout master, git pull, git checkout <tvoja branch>, git rebase master, git push`)
5. na githube choď na [svoju vetvu](https://github.com/projektXP/hra/branches) a otvor **pull request**
6. ostatní sa môžu ku kódu vyjadriť (review)
7. keď nie sú ďalšie pripomienky (a nevznikli medzičasom nové konflikty), môžeš stlačiť na githube tlačítko merge pull request

### Základy gitu

Prečítajte si ľubovoľný tutoriál kvôli základom.
Git môžete obsluhovať z konzoly alebo cez GUI PyCharmu (pýtajte sa Miša Puškela).

#### Filozofia
**Commit** je množina zmien súborov. Commit si môžete predstaviť ako vrchol grafu, ktorý ukazuje na svojho predchodcu - predošlý commit (predošlú verziu). 

[Commity teda tvoria graf](https://github.com/projektXP/hra/network) (orientovaný, acyklický) a na niektoré vrcholy si pamätáme odkazy - tieto pointre voláme **branch**-e.

U seba pracujete so svojou lokálnou kópiou repozitára / s nejakou branchou. Keď spravíte nejaké zmeny a chcete  z nich vytovriť commit, musíte si ich najprv označiť - stanú sa **staged**. A potom viete zo stagenutých zmien spraviť commit. Všetky zmeny teda môžu mať 3 stavy: unstaged, staged, committed. Commit potom pošlete na server.

Keď sa zmení master a potom chcete vaše zmeny vložiť do mastera, potrebujete aktualizovať váš nový kód. Používajú sa 2 spôsoby: merge a rebase. My budeme používať **rebase** - do vašej vetvy sa vloží master a vaše commity sa presunú na vrch. Pokiaľ ste obaja editovali rovnaké riadky kódu, môžu nastať konflikty - treba ich vyriešiť / postupovať podľa pokynov konzoly.

#### Časté príkazy
- `git status` - ukáže vám aktuálny stav repozitára (staged, unstaged zmeny)
- `git log` - zoznam commitov v aktuálnej vetve
- `git pull` - stiahne vám aktuálnu verziu
- `git add <subor>` / `git add .` - pridá zmeny do stage
- `git commit -m '<sprava>'` - vytvorí commit, v ktorom su staged zmeny
- `git push` - pošle vaše commity na git server (github), **do master branch nepushujeme**
- `git checkout <názov branch-e>` - prepne vás na inú branch, `git status` vám povie, na akej ste branch
- `git checkout -b <názov branch-e>` - vytvorí branch (nový pointer na aktuálny commit)
- [google.com](http://google.com)

#### Názvy
Commit messages: píšeme ich po anglicky, vyhýbajte sa minulému času (`add attribute to object, objects collide with walls, ...`)

Branches: mali by zodpovedať 1 issue, niekedy môže byť viac issues v 1 branchi. Ak branch zodpovedá 1  issue, môžte v názve mať číslo issue (`42-add-new-monsters`). 