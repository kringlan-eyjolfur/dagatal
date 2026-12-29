# Vinnureglur fyrir GitHub Copilot og Cowork (sparnaður í AI-notkun)

Samþykkt af Eyjólfi Árnasyni 29.12.2026. Sama regla er skráð í Architecture & Knowledge Hub (Design Principles, DP-AI-01). Reglurnar koma til viðbótar gildandi reglum verkefnisins (README, docs/) en koma ekki í stað þeirra.

1. **Engin tvívinna.** Áður en vinna hefst skaltu athuga opin PR, opin issues og núverandi kóða. Ef sama verk er þegar í vinnslu skaltu halda áfram þar.
2. **Hámark tvær lagfæringartilraunir.** Ef sama villa kemur aftur eftir tvær tilraunir skaltu hætta að reyna. Greindu rót vandans, skráðu hana í PR-athugasemd og breyttu um nálgun eða merktu PR sem BLOCKED.
3. **Enginn óþarfa endurlestur.** Lestu aðeins þær skrár sem breytingin snertir og fyrirliggjandi niðurstöður (CI-skýrslur, test-report, PR-athugasemdir). Ekki lesa allt kóðasafnið aftur.
4. **GitHub Actions sér um prófanir.** Ekki endurtaka með AI prófanir sem CI keyrir. Skrifaðu prófin, en láttu CI staðfesta þau.
5. **GitHub Copilot forritar.** Cowork samhæfir og endurskrifar ekki kóða sem Copilot getur lagað sjálfur.
6. **Ein lausn í einu.** Eitt PR fyrir hvert verk. Ef tvítekin vinna finnst skaltu sameina hana í eitt PR með tilvísun. Engu er eytt og PR er ekki lokað sjálfvirkt.
7. **Ódýrasta viðeigandi líkan.** Notaðu sjálfgefið/ódýrasta líkan sem hentar. Dýrari líkön aðeins þegar verkið krefst þess.
8. **Stutt skil.** Lokasvar í PR er aðeins **DONE**, **PARTIAL** eða **BLOCKED**, ásamt staðfestum prófunum (CI-keyrsla) og því sem vantar.
9. **Yfirferð.** Atriði sem varða öryggi, heimildir, tvísendingar og gagnatap skal laga strax. Önnur yfirferðaratriði má skrá sem nýtt issue frekar en að stækka PR.

Engar breytingar á framleiðslu og engin sameining PR án útgáfuskilyrða og samþykkis Eyjólfs.
