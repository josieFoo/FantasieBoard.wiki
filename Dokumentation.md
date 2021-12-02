# Datenbankbeschreibung
## **community**
### Schema
- **community**(<u>id</u>, community name)
### Beschreibung
- Die Tabelle 'community' enthält eine Liste der Namen von Communities.
- id ist Fremdschlüssel für 'community_moderator', 'articles', ggf. 'likes', 'read' etc.

## **community_moderator**
### Schema
- **community_moderator**(community_id, admin_id)
### Beschreibung
- Die Tabelle 'community_moderator' enthält wer(admin) für welche community zuständig ist.

## **users**
### Schema
- **users**(<u>id</u>, <u>pseudo_name</u>, superuser, created_at, mail_adress, password)
### Beschreibung
- Die Tabelle 'users' enthält die Liste von allen Usern.
- id, pseudo_name sind Primärschlüssel. pseudo_name ist ein Anzeigename, der auf dem Community Board angezeig wird, und ebenfalls einzigartig.
- superuser hat die Datentyp 'boolean' und sagt, ob der User die oberste Berechtigung(Benennung von Admin etc.) hat. 
- id ist Fremdschlüssel für die Tabelle 'community_moderator', 'comments', 'articles', und ggf. 'likes', 'reads'

## **articles**
### Schema
- **articles**(<u>community_id</u>, <u>article_num</u>, title, author_id, pinned, written_on, rich_txt, attached_type, attached)
### Beschreibung
- Die Tabelle 'articles' enthält die Beiträge und die Informationen über sie sowie Standort(community), Autor, Titel und ggf. angehängte Daten.  
- community_id, article_num sind Primärschlüssel und sagen welcher Beitrag zu welcher Community gehört.
- community_id, article_num sind Fremdschlüssel für die 'comments' und 'likes' Tabelle. Somit kann welcher Beitrag welche Comments hat und wieviel Likes bekommen hat ermittelt werden.
- author_id sagt, dass wer den Beitrag geschrieben hat, und ist der Fremdschlüssel für die Tabelle 'comments' und 'users'.
- written_on enthält die Zeitstempel eines Beitrags.
- pinned hat die Datentyp 'boolean' und sagt, ob ein Beitrag vom Moderator(admin) ganz oben angeheftet werden soll.
- attached_type sagt welche Datentyp die Daten im Anhang hat.
- attached enthält selbst die angehängte Data.

## **comments**
### Schema
- **comments**(<u>community_id</u>, <u>article_num</u>, <u>comment_id</u>, user_id, written_on, rich_txt)
### Beschreibung
- Die Tabelle 'comments' enthält die Kommentare von den geschriebenen Beiträgen und die Informationen über sie.
- community_id, article_num, comment_id sind Primärschlüssel.
- community_id, article_num sind Fredmschlüssel für die Tabelle 'articles'. So kann 'welche Kommentare zu welchem Beitrag gehört' ermittelt werden.
- user_id ist Fremdschlüssel für die Tabelle 'users' und referenziert das Attribut 'id'.

## likes
### Schema
- **likes**(community_id, article_num, user_id)
### Beschreibung
- Die Tabelle 'likes' enthält die Informationen darüber wer(user) welchen Beitrag von welcher Community geliket hat.
- 'user_id' ist Fremdschlüssel und referenziert das Attribut 'id' von der Tabelle 'users'.
- 'community_id, article_num' sind Fremdschlüssel und referenziert die Attributen 'community_id, article_num' von der Tabelle 'articles'.

