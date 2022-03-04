# Protokoll 19. Nov. 2021
- Projekt beginnt.
- Projekt vorgestellt.
- Python Django kommt zum Einsatz
- Die erste Aufgabe
 > DB entwerfen

 > Django-Projekt erstellen

# Protokoll 26. Nov. 2021
- Datenbankentwurf steht.
- Entwicklungsumgebung eingerichtet.
- Models sollen erstellt werden.

# Protokoll 3. Dez. 2021
- Datenbankschema geklärt, steht in Wiki.
- GitHub auf WSL neu konfiguriert. 

# Protokoll 10. Dez. 2021
- Die Modells korrigiert.
- Über die Feature Gedanke konkreter machen.
- 'migrations' rein in die gitignore/DB-Konflikte gelöst.(__pycache__, db.sqlite3)
- Issue #4 erstellt.
  - Dokumentation.
  - String Repräsentation.
  - Model Manager.

# Protokoll 17. Dez. 2021
- Erst wird die default-Model-Manager benutzt.
- Ein paar Klassenmethoden sind geschrieben. Im Laufe der Entwicklung werden wir erkennen, welche weiteren Funktionen gebrauchen werden.
- Issue #5 erstellt.
  - Views erstellen.

# Protokoll 24. Dez. 2021
- An den Views weitergearbeitet.
  -  Dynamische Erstellung von Links(anker)
- Issue #6 erstellt.
  - View für User Profile.

# Protokoll 31. Dez. 2021
- Eine neue Entscheidung!
  - Wir benutzen 'default user class'! weil es cool ist.
  - Users.objects -> User.objects
  - Alle Views nachschauen nach den richtigen Attributen.
  - login seite (View? Form?) erstellen

# Protokoll 7. Jan. 2022
- Sitzung fällt aus.
  - Der Umzug läuft weiter.
  - new branch: 7-class-change

# Protokoll 10. Jan. 2022
- Issue #6, #7 geschlossen.

# Protokoll 14. Jan. 2022
- User Authentication implementiert.
- neue TODO's: Admin Frontend

# Protokoll 21. Jan. 2022
- Sitzung fällt aus.

# Protokoll 28. Jan. 2022
- TODO's:
  - All user can edit Author id and Community id, even if there are initial values. Fix this.
  - Redirect works not correctly. Fix this. Done.

# Protokoll 4. Feb. 2022
- new issue opened
  - Like
  - pinned list in context
- css/bootstrap
- clean the codes.
- admin frontend
- community manager

# Protokoll 11. Feb. 2022
- Finde heraus optimale Methode für Like-Feature
  - JS, mit oder ohne? Mit! (Lernzweck)
- TODO's: Like, admin frontend(community manager), test function, release

# Protokoll 18. Feb. 2022
- Like mit counter, undo implementiert (ohne JS)
- redirect/HTML/CSS reworked
- 404 Not Found behandelt

# Protokoll 25. Feb. 2022
- Comments counter implementiert
- Admin Frontend/Search Fields implementiert

# Protokoll 4. Mär. 2022
- Releasetatik angeschaut