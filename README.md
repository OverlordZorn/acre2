# Pictures for the Babel feedback pull request

Pictures for https://github.com/IDI-Systems/acre2/pull/1467, which makes visible who is speaking which language. The pull request links them by branch and file name: replace a file here and it shows the new version.

- Taken on 2026-12-26 at 1920x1080 in the VR world, with ACRE2 built from `feature/babel-feedback`, CBA and ACE. The `names_*` pictures also have DUI - Squad Radar. The two of the style "ACE name tag" are from 2026-12-27, the ones of the default displays from 2026-12-29.
- The player knows English and Russian and is speaking English. So Russian is "RU", Pashtu is "?" and English shows nothing.
- The speakers are AI with scripted speaking events, no real voices.

**Contents:** [Default displays](#default-displays) · [Same scene in every style](#the-same-scene-in-every-style) · [Speech bubbles](#speech-bubbles) · [Off screen](#speakers-off-screen) · [Walls and vehicles](#walls-and-vehicles) · [Radio line](#radio-line) · [Zeus](#zeus) · [ACE name tags and DUI](#next-to-ace-name-tags-and-dui)

## Default displays
At the ACE name tags: the names say what they speak. All but "Silent" are talking, and "EN same" speaks the player's language. The two at the edges are civilians, for whom ACE shows no tag. The pictures are cut out of the screen.
![Language as text next to the sound wave of the ACE name tags](default_nametags.png)

With the small speech bubble (setting):
![Language in a small speech bubble next to the sound wave](default_nametags_bubble.png)

Hint at the bottom right for speakers who are not in sight. It shows the game's own name for the AI. Speaker behind a wall, with the faint text at the name tag:
![Wall with a faint RU and the hint](default_wall.png)

Speaker behind the player, a known and an unknown language:
![Hint, known language](default_hint_known.png)
![Hint, unknown language](default_hint_unknown.png)

Radio transmission:
![Hint, radio transmission](default_hint_radio.png)

## The same scene in every style
All of these are off by default.

Left to right: Russian whispered at 3 m, Russian at 6 m, Pashtu at 9 m, then Russian and Pashtu shouted and Russian at normal volume at 25 m, and Russian behind the wall at 13 m.

### Speech bubble
![Speech bubble](babel_compare_bubble.png)

### Plain text
![Plain text](babel_compare_text.png)

### Marker with arrow
![Marker with arrow](babel_compare_marker.png)

### Subtitles with arrow
At most four lines, so three of the seven speakers have none.
![Subtitles with direction](babel_compare_subtitles.png)

With ACRE2's volume bar open:
![Subtitles below the volume bar](babel_subtitles_volumebar.png)

<details>
<summary>The same four on a bright background</summary>

Speech bubble
![Speech bubble, bright background](babel_compare_bubble_bright.png)
Plain text
![Plain text, bright background](babel_compare_text_bright.png)
Marker with arrow
![Marker with arrow, bright background](babel_compare_marker_bright.png)
Subtitles with direction
![Subtitles, bright background](babel_compare_subtitles_bright.png)
</details>

## Speech bubbles
Two of the six speakers have no bubble: the one on the left speaks English, the one next to them whispers from 12 m away.
![Six speakers, four with a bubble](babel_speakers.png)

Three rows at 8, 16 and 28 m. Each row from left to right: whisper, quiet, normal, loud, shout. The whispers have no bubble (they reach about 4 m), and neither has the quiet voice at 28 m.
![Voice volumes](babel_volumes.png)

## Speakers off screen
One speaker is ahead. The others are to the right, behind on the left (shouting) and right behind the player (whispering).

Marker: arrows at the edge of the screen
![Marker, speakers off screen](babel_offscreen_marker.png)

Subtitles: arrows in the rough direction, up is ahead
![Subtitles, speakers off screen](babel_offscreen_subtitles.png)

## Walls and vehicles
Two speakers at 12 m, the right one behind a wall (default opacity 35 %):
![Behind a wall](babel_wall.png)

The same without the wall:
![Wall gone](babel_sight_clear.png)

Two speakers at 19 m, one on foot and one driving a Hunter. ACRE2's vehicle attenuation is 0.5 there, which shortens the range from 30 to 15 m, so the driver has no bubble:
![Closed vehicle](babel_vehicle.png)

## Radio line
One line for each radio that receives another language: radio, language, ear, channel and PTT key.
![Radio line](babel_radio.png)

With radio names (setting):
![Radio line with radio names](babel_radio_names.png)

## Zeus
The addon draws the tags for players only. The people here are AI, so the picture mission draws the addon's own tag list. Speech bubbles and notifications come from the addon itself.

Key held: all languages, the current one first and highlighted
![Zeus, all languages](babel_zeus.png)

Key held, current language only (setting)
![Zeus, current language only](babel_zeus_current.png)

Key held, from about 60 m up: only the current language
![Zeus, zoomed out](babel_zeus_high.png)

Speech bubbles for the two who are talking (setting, off by default)
![Zeus, speech bubbles](babel_zeus_bubbles.png)

Notifications for the same two (setting, off by default)
![Zeus, notifications](babel_zeus_notification.png)

## Next to ACE name tags and DUI
Five soldiers whose names say what they speak. All but "Silent" are talking, and "EN same" speaks the player's language. ACE shows a sound wave above the name of whoever is talking. For the pictures, ACE's name tags are set to show AI and to reach 15 m instead of 5 m, and the picture mission tells ACE who is talking.

Speech bubble
![ACE name tags, speech bubble](names_ace_bubble.png)

Speech bubble, speaker 3 m away
![ACE name tags, speech bubble, close](names_ace_close.png)

Plain text
![ACE name tags, plain text](names_ace_text.png)

Marker
![ACE name tags, marker](names_ace_marker.png)

Style "ACE name tag": next to the sound wave, and for the civilian on the left, who has no name tag, in its place:

![ACE name tag style, sound waves](names_ace_nametag.png)

The same next to rank icons:

![ACE name tag style, rank icons](names_rank_nametag.png)

Subtitles, above the DUI radar
![ACE name tags, subtitles](names_ace_subtitles.png)

ACE shows the rank instead of the sound wave right after somebody stopped talking, while the language is still shown for a moment. All of them are captains here, the tallest rank icon:
![Speech bubble above rank icons](names_rank_bubble.png)
![Plain text above rank icons](names_rank_text.png)
![Marker above rank icons](names_rank_marker.png)

With a radio line on the left
![DUI, speech bubble, radio line](names_dui_radioline.png)

<details>
<summary>The same with DUI's name tags switched on</summary>

DUI shows its name tag, the red name in the middle of the screen, only for the unit under the crosshair. Here it is up in the plain text picture and fading in the speech bubble one.

Speech bubble
![DUI, speech bubble](names_dui_bubble.png)
Speech bubble, speaker 3 m away
![DUI, speech bubble, close](names_dui_close.png)
Plain text
![DUI, plain text](names_dui_text.png)
Marker
![DUI, marker](names_dui_marker.png)
Subtitles
![DUI, subtitles](names_dui_subtitles.png)
</details>
