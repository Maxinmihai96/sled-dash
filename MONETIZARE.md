# Sled Dash – plan pentru actualizarea 1.1 (după aprobarea în App Store)

Versiunea 1.0 NU are plăți reale și NU are reclame. Monedele se câștigă doar jucând.
În 1.1 se adaugă următoarele (In-App Purchases + reclame cu recompensă).

## 1. Cumpărare directă animale (Non-Consumable)
| Product ID | Animal | Preț |
|---|---|---|
| sleddash.rider.panda | Panda | 0,99 € |
| sleddash.rider.king | Pinguin Rege | 0,99 € |
| sleddash.rider.bear | Urs polar | 0,99 € |
| sleddash.rider.bunny | Iepure | 1,99 € |
| sleddash.rider.shiba | Shiba | 1,99 € |
| sleddash.rider.fox | Vulpe | 1,99 € |
| sleddash.rider.husky | Husky | 2,99 € |
| sleddash.rider.wolf | Lup | 2,99 € |
| sleddash.rider.stag | Cerb | 3,99 € |
| sleddash.rider.horse | Cal | 3,99 € |
| sleddash.rider.unicorn | Unicorn | 4,99 € |

Rața și broasca rămân doar pe monede.

## 2. Pachete de monede (Consumable)
| Product ID | Conținut | Preț |
|---|---|---|
| sleddash.coins.small | 2.500 monede | 0,99 € |
| sleddash.coins.medium | 7.500 monede („Popular”) | 2,49 € |
| sleddash.coins.large | 20.000 monede | 4,99 € |
| sleddash.starter | Pinguin Rege + 3.000 monede + 1 scut (o singură dată) | 1,99 € |
| sleddash.noads | Fără reclame (Non-Consumable) | 1,99 € |

## 3. Reclame cu recompensă (AdMob Rewarded)
- Pe ecranul „Bum!”: „Continuă gratis” (în loc de 200 monede) – max 1 dată pe cursă.
- După cursă: „Dublează monedele”.
- Opțional: 1 cutie surpriză gratis pe zi.
Fără reclame forțate (interstitial) – ele enervează și scad notele.

## 4. Prețurile în monede (deja în joc)
Animale: Rață 500, Broască 1.000, Panda 2.000, Pinguin Rege 2.500, Urs 3.500, Iepure 5.000, Shiba 7.500, Vulpe 10.000, Husky 14.000, Lup 18.000, Cerb 24.000, Cal 30.000, Unicorn 50.000.
Sănii: Ocean 300, Lime 600, Roz 900, Mentă 1.200, Stejar 1.600, Gheață 2.000, Carbon 2.500, Aur 4.000, Crom 5.500, Candy 7.500, Lavă 8.500, Neon 9.000, Galaxie 10.000.

## Note tehnice
- Progresul (monede, animale) e salvat în localStorage, cheia `sled_save` (JSON: coins, own[], rider, sled...).
- Pentru a debloca un produs cumpărat: adaugă id-ul în `SV.own` (ex. 'unicorn') și apelează `save()`; pentru monede: `SV.coins += N; save();`.
