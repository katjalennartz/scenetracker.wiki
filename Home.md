Wiki WIP   
# Beschreibung

Dieses Plugin ist ein Szenentracker für RPGs. 
Beim erstellen einer Szene können Teilnehmer, Ort und Datum, sowie Zeit (feste Uhrzeit oder Texteingabe) hinzugefügt werden, sowie eine zusätzliche Triggerwarnung für Szenen. 
Die Szenen werden im Profil angezeigt und dort nach Ingame-Datum sortiert ausgegeben. Szenen werden auf dem Index angezeigt, wenn der User das wünscht. Hier kann pro Szene eingestellt werden, ob die Szene immer angezeigt wird, wenn jemand anders als der User selbst gepostet hat, oder wenn ein bestimmter User gepostet hat. 

Im UserCP kann der User sich alle Szenen anzeigen lassen und sie filtern (Bestimmter Charakter - Dran? Beides, Ja oder Nein - Geschlossen? Ja oder nein). Außerdem kann man sich die Szenen auch nach einem Spieler filtern lassen. 

Szenen können in einem Minikalender im Footer (oder Header, dann sind Änderungen in den Templates nötig) oder/und im Kalender angezeigt werden . User können bestimmen, welche Szenen sie angezeigt bekommen. Die des Charakters mit dem sie online sind, die von allen eigenen Charakteren oder die von allen Charakteren des Forums. 

## ACP
Einstellungen: 
* Ob der Accountswitcher benutzt wird oder nicht
* Ob das Thema erledigt/unerledigt benutzt wird. (wenn ja aktiviert, wird beim schließen das Thema auch als erledigt markiert)
* Indexanzeige - Werden die Szenen auf dem Index angezeigt?
* Ob MyAlerts benutzt werden soll um den Benutzer über neue Szenen/Antworten zu informieren.
* Ob eine Private Nachricht verschickt werden soll um den Benutzer über neue Szenen/Antworten zu informieren.
* Ingame - Die ID des Ingames
* ID des Archivs.
* Geburtsfeld für Kalender. Standard, Profilfeld ( Wichtig (Format dd.mm.YYYY) ) oder Feld des 'Steckbrief im UCP Plugin'
* Geburtstagsfeld ID? Angabe der Profilfelds-ID oder der Bezeichnung für das Feld im 'Steckbrief im UCP Plugin'
* Erinnerung: Soll und wenn ja, nach wie vielen Tagen soll der User eine Erinnerung angezeigt bekommen?
* Ingame Zeitaum. Format: 2024-04, 2024-06, 2024-07
* Ingame Zeitraum 1. Tag: Datum des 1. Tags
* Ingame Zeitraum letzter Tag: Datum des letzter Tags
* ausgeschlossene Foren
* Kalender Szenen Ansicht - Alle Szenen: Dürfen Mitglieder auswählen das die Szenen von allen Charakteren angezeigt werden?
* Kalender Szenen Ansicht - Alle eigenen Szenen: Dürfen Mitglieder auswählen das die Szenen von allen eigenen (verbundenen) Charakteren angezeigt werden?
* Kalender Szenen Ansicht - Szenen des Charaktes: Dürfen Mitglieder auswählen das die Szenen nur von dem Charakter angezeigt werden, mit dem man online ist?
* Angabe Tageszeit: Soll das Datum für eine Szene mit fester Zeit (Datum + Zeit z.B. 24.02.01 - 11:00) oder mit offener Zeit, als Textfenster (z.B. Mittags) angegeben werden?

## Variablen

| Template  | Stelle           | Variable (bzw. hinzufügungen) |
| --------- | ---------------- | ----------------------- |
| newreply  | vor {$posticons} | {$scenetrackeredit}     |
| editpost  | vor {$posticons} | {$scenetrackeredit}     |
| newthread | vor {$posticons} | {$scenetrackeredit}     |
| showthread    | hinter {$thread['subject']} | {$scenetracker_showthread} |
| forumdisplay_thread | hinter {$thread['multipage']}</span> | {$scenetrackerforumdisplay} |
| index | hinter {$header} | {$scenetracker_index_reminder} |
| index | vor {$footer} | {$scenetracker_index_main} |
| member_profile | nach {$avatar} | `</td></tr><tr><td colspan="2">{$scenetracker_profil}</td>` |
| usercp_nav_misc | nach `<tbody style="{$collapsed['usercpmisc_e']}" id="usercpmisc_e">`| `<tr><td class="trow1 smalltext"><a href="usercp.php?action=scenetracker">Szenentracker</a></td></tr>` |
| calendar_weekrow_thismonth | nach {$day_events}| {$scene_ouput}{$birthday_ouput} |

## Wichtige Änderung für Kalender  
Patch aus dem Upload importieren und aktivieren.  
**oder**   
calendar.php:    
suchen nach.   
`eval("\$day_bits .= \"".$templates->get("calendar_weekrow_thismonth")."\";");`.   
darüber einfügen    
`$plugins->run_hooks("calendar_weekview_day");`

## Templates

