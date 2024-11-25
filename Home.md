**Achtung** 
Das Wiki ist gerade im Aufbau und bezieht sich auf die Version 1.0.10 die noch nicht online ist.

# Hinweis
Achtung ab der neusten Version 1.0.10 (noch nicht online) muss das RPG Modul von Lara installiert sein.  
[Zum Download](https://github.com/little-evil-genius/rpgstuff_modul)  

# Beschreibung

Dieses Plugin ist ein Szenentracker für RPGs. 
Beim erstellen einer Szene können Teilnehmer, Ort und Datum, sowie Zeit (feste Uhrzeit oder Texteingabe) hinzugefügt werden, sowie eine zusätzliche Triggerwarnung für Szenen. 
Die Szenen werden im Profil angezeigt und dort nach Ingame-Datum sortiert ausgegeben. Szenen werden auf dem Index angezeigt, wenn der User das wünscht. Hier kann pro Szene eingestellt werden, ob die Szene immer angezeigt wird, wenn jemand anders als der User selbst gepostet hat, oder wenn ein bestimmter User gepostet hat. 

Im UserCP kann der User sich alle Szenen anzeigen lassen und sie filtern (Bestimmter Charakter - Dran? Beides, Ja oder Nein - Geschlossen? Ja oder nein). Außerdem kann man sich die Szenen auch nach einem Spieler filtern lassen. 

Szenen können in einem Minikalender im Footer (oder Header, dann sind Änderungen in den Templates nötig) oder/und im Kalender angezeigt werden. User können bestimmen, welche Szenen sie angezeigt bekommen. Die des Charakters mit dem sie online sind, die von allen eigenen Charakteren oder die von allen Charakteren des Forums. 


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
| search_results_threads_thread | optional einzufügen| {$sceneinfos} |


## Wichtige Änderung für Kalender  
Patch aus dem Upload importieren und aktivieren.  
**oder**   
calendar.php:    
suchen nach.   
`eval("\$day_bits .= \"".$templates->get("calendar_weekrow_thismonth")."\";");`.   
darüber einfügen    
`$plugins->run_hooks("calendar_weekview_day");`

## Templates

