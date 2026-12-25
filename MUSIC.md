# Music and sound on Kato Reels

From Nov 27, 2026 Reels use licensed music and sound effects from Epidemic Sound (Obay's account) in place of the generated sound.
Only the finished videos live in this repo. Never commit a downloaded track or sound effect file.

| Reel | Track | Artist |
|---|---|---|
| 2026-11-27_fri_list | For Chamela | Will Harrison |
| 2026-11-27_did_it_post | Streets of Missouri | Peace Reels |
| 2026-11-28_take_it_back | Next Time | Dovetail |
| 2026-11-28_era | Where I Want to Be | Sunfish Grove |
| 2026-11-29_three_checks | A Walk Among the Clouds | Imprismed |
| 2026-11-29_why_no_match | Scarily Similar | Alfie-Jay Winters |
| 2026-11-30_office_afternoon | Zaidi | Sonny Simba |
| 2026-11-29_records_reconciled (posts Nov 30) | Morning Light | Onda Norte |
| 2026-12-01_time_back (posts Dec 5) | Ice Fields | Martin Gauffin |
| 2026-12-01_ask_kato | jokk | bomull |
| 2026-12-01_reconciled | Starlight Over Frosty Plains | William Benckert |
| 2026-12-02_month_end | Through the Blaze | Rasmus Faber |
| 2026-12-02_who_posts | Walking Away | Peace Reels |
| 2026-12-03_bulk_payment | For Some Time (Instrumental Version) | Daniel Gunnarsson |
| 2026-12-03_says_paid | Snoozy Sue | Mid Knight |
| 2026-12-04_deposits_match | Meadows of North | William Claeson |
| 2026-12-04_eobs_posted | Toner | Ever So Blue |
| 2026-12-05_owner_saturday | Doing Fine | Eric Feinberg |
| 2026-12-05_after_close | Meet Me When the Snow Falls | Wendy Marcini |
| 2026-12-06_monday_list | In Bloom (Instrumental Version) | Victor Lundberg |
| 2026-12-06_friday_deposits | Cotton | Christophe Gorman |
| 2026-12-07_eft | Longing | William Claeson |
| 2026-12-07_which_payer | A Better Way (For a Rainy Day) | Martin Klem |
| 2026-12-08_all_match | Reimagine | Megan Wofford |
| 2026-12-08_stay_late | El Invernadero | Will Harrison |
| 2026-12-09_eob_stack | You're My Sweetheart (Instrumental Version) | Ten Towers |
| 2026-12-09_lunch_back | Night Bloom | Hara Noda |
| 2026-12-21_month_reached | Ever After | William Claeson |
| 2026-12-21_one_short | Lucid | Ballpoint |
| 2026-12-22_contractual_adjustment | Figurines | Hara Noda |
| 2026-12-22_before_friday | Skyline | Sulu |
| 2026-12-22_last_evening | In Spite of All (Instrumental Version) | Ten Towers |
| 2026-12-23_day_before_break | Body Of Water (Instrumental Version) | Velee |
| 2026-12-23_wednesday_list | All Is Good | Sarah, the Illstrumentalist |
| 2026-12-24_office_closed | Noonvale | Sam Rankin |
| 2026-12-24_closing_early | Dream Mingle | Sum Wave |
| 2026-12-24_before_we_close | Nightcap | Auxjack |
| 2026-12-25_pancakes | A Wishful Night | Martin Landström |
| 2026-12-25_allowed_amount | Linger | William Claeson |
| 2026-12-26_leftovers | Scratching My Head | Rikard From |
| 2026-12-26_walking_into | sockervadd | bomull |
| 2026-12-27_ledger_balance | Phases | Cushy |
| 2026-12-27_sunday_couch | Five Star Day | Will Harrison |
| 2026-12-27_december_list | Lost in the Mail | Dylan Sitts |
| 2026-12-28_back_from_break | Galápagos | André Aguado |
| 2026-12-28_over_the_break | sakura | bomull, Mizlo |
| 2026-12-29_recoupment | Cadence | Ever So Blue |
| 2026-12-29_last_tuesday | Good Vibes (Instrumental Version) | East of Heaven |
| 2026-12-29_close_december | Cruising | Beck and Call |
| 2026-12-30_first_half_hour | I Know What I Must Do | Will Harrison |
| 2026-12-30_december_visits | Floater | Auxjack |
| 2026-12-31_years_last | Weightless | dvine |
| 2026-12-31_new_years_eve | I'll Be There (Instrumental Version) | Eva Hummingbird |
| 2027-01-01_off_your_desk | Misty Blue (Instrumental Version) | Velvet Moon |
| 2027-01-01_give_up_list | Underwater Levels | baegel |
| 2027-01-01_benefit_year | Vänskap | William Claeson |

Message sounds on the thread Reels: Epidemic Sound "User Interface, Alert, Notification, Message, Text 05" (sent, sound effect id d574019e-3f55-4784-b092-36ebb3fb4221) and "Text 02" (received, id 7bb0265e-6b48-4e13-a3be-83170b4255d1).

How a track is applied (`python3 score.py <video.mp4> <track.mp3>`, see its docstring): the video stream is kept as rendered; the track is cut from its first full section to the video's length,
faded in over 0.3 s and out over 1.4 s, levelled to about -17 LUFS, and mixed with any message sounds at the moments messages appear.
Do not reuse a track within 4 weeks.

Choosing tracks: instrumental only (no vocals), 70 to 125 bpm, moods such as hopeful, calm, relaxed, laid back, optimistic, warm. Avoid sad, dark, suspenseful, epic or children's music. Vary the genre from day to day (solo piano, acoustic guitar, lo-fi, soft house, light jazz). Add every new video's track to the table above.
