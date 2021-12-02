# Datenbankbeschreibung
## **community**(<u>id</u>, community name)
- Enthält eine Liste der Namen von Communities
- id ist Fremdschlüssel für 'community_moderator', 'articles', ggf. 'likes', 'read' etc.
## **community_moderator**(community_id, admin_id)
- Enthält wer(admin) für welche community zuständig ist.
## **users**(<u>id</u>, <u>pseudo_name</u>, superuser, created_at, mail_adress, password)
- Enthält die komplette Liste von Usern.
- id, pseudo_name sind Primärschlüssel.
- id ist Fremdschlüssel für die Tabelle 'community_moderator', 'comments', 'articles', und ggf. 'likes', 'reads'
## articles(<u>community_id</u>, <u>article_num</u>, title, author_id, pinned, written_on, rich_txt, attached_type, attached)
- community_id, article_num sind Primärschlüssel und sagen welcher Beitrag zu welcher Community gehört.
- author_id sagt, dass wer den Beitrag geschrieben hat, und ist der Fremdschlüssel für die Tabelle 'comments' und 'users'.
- written_on enthält die Zeitstempel eines Beitrags.
- pinned hat die Datentyp 'boolean' und sagt, ob ein Beitrag vom Moderator(admin) ganz oben angeheftet werden soll.
- attached_type sagt welche Datentyp die beigefügte Daten hat.
## comments(<u>community_id</u>, <u>article_num</u>, <u>comment_id</u>, user_id, written_on, rich_txt)
-
-
-


## likes(<u></u>)

