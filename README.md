# wach v4 🔍🔒
### by MODMAN

bro its not a virus i promise 😭 run it in virustotal if you dont trust me fr, its literally just python and a bat file

---

## what is this thing

so basically windows will just... silently encrypt your drive without telling you. yeah. like it just does it in the background and you'd never know. this tool watches your drives in real time AND lets you encrypt or decrypt them yourself without ever touching windows settings

---

## ok what do i actually get

- dark mode gui (looks clean ngl)
- checks every 100ms — thats as fast as windows will let us go
- color coded cards, green = youre good, red = uh oh encryption detected
- loud orange alert if anything changes on its own
- logs everything to a txt file so you have proof
- watches drives C through G automatically
- 🔒 encrypt button — starts bitlocker on any drive with one click
- 🔓 decrypt button — removes encryption completely with one click
- confirmation popup before doing ANYTHING so you cant accidentally nuke yourself 💀
- recovery key auto saved to a txt file right next to the program when you encrypt — dont lose it

---

## how to run this thing

aight so first. you need python. just go to python.org and grab it its free dont worry about it

once you got that:
1. download both files — `wach_v4.py` and the bat file
2. throw em in the same folder doesnt matter where
3. double click `wach_runer.bat`, it handles the admin stuff automatically
4. thats it bro youre running

### ⚠️ important — check your filename
sometimes when you download the .py file it gets renamed to `wach_v4_py.py` or something weird like that. make sure its named exactly `wach_v4` if your os hides extentions or the bat wont find it

---

## the encrypt and decrypt buttons

when you hit encrypt it pops up asking if youre sure — just hit yes and itll start. watch the percentage go up live in the gui. your recovery key gets saved automatically to the same folder, keep that safe or youre cooked if you forget your password

when you hit decrypt same thing — confirm, and watch the percentage drop back to 0%

---

## something not working? use debug mode

if the program isnt opening run `wach_debug.bat` instead — it wont close so you can actually read the error. itll tell you exactly whats wrong like:
- cant find the py file (probably a filename issue, see above)
- python not installed
- wrong folder

fix whatever it says and youre good
or report bug
---

## why does it need admin

manage-bde (the windows tool this uses under the hood) needs admin to read AND control encryption status. the bat file handles this automatically so you dont have to do anything weird

---

## the files

- `wach_v4.py` — the actual program
- `wach_runer.bat` — launches it as admin, double click this one
- `wach_debug.bat` — run this if something breaks, it shows you the error

---

made by MODMAN 👾 and thx to anthropic ai you know *he kind of wrote over 90 to 99% of everything i am just the ideas man*
