# Mikkosen Lomamökit — Verkkosivuprojekti

## Projektin kuvaus

Uudistettu verkkosivusto olemassa olevalle mökkivuokrausyritykselle. Alkuperäinen sivu (https://www.mikkosenmokit.net/) on vanhentunut taulukkorakenne, jolle tehtiin moderni yksisivuinen HTML/CSS/JS-toteutus.

---

## Yrityksen tiedot

- **Yritys:** Rantala Farmi
- **Y-tunnus:** 3278270-5
- **Osoite:** Mikkolanniementie 115, 58620 Lohilahti
- **Puhelin:** 0400 153 128
- **Sähköposti:** rantalafarmi@outlook.com
- **Sijainti:** Lohilahti, Etelä-Savo — Saimaan/Pihlajaveden rannalla, 65 km Savonlinnasta etelään

---

## Mökit

### 1. Harjuranta
- Rakennettu 1999, hirsi
- Ranta 25 m, matala hiekkapohja, lapsiystävällinen
- 2 makuuhuonetta (2+2 vuodetta) + makuuparvi (2 vuodetta) = **8 vuodetta**
- Keittiö, olohuone, pukuhuone, pesuhuone, sauna, eteinen, 2 avokuistia
- Varustelu: sähkövalo, sähköliesi, jääkaappi/pakastin, sähkölämmitys, varaava takka, lämmin/kylmä vesi, suihku, WC, mikroaaltouuni, TV, radio, astianpesukone, pyykinpesukone, kuivauskaappi, ulkogrilli, oma vene

**Hinnasto 2026:**
| Kausi | €/vko |
|---|---|
| 3.1.–25.4.2026 | 580 € |
| 25.4.–13.6.2026 | 650 € |
| 13.6.–29.8.2026 | 790 € |
| 29.8.–31.10.2026 | 650 € |
| 31.10.–19.12.2026 | 580 € |
| 19.12.2026–2.1.2027 | 650 € |

Loppusiivous: 80 € · Liinavaatteet: 15 € / hlö

---

### 2. Kukkaniemi
- Rakennettu 1995, hirsi
- Ranta 30 m, matala hiekkapohja
- 2 makuuhuonetta (2+2 vuodetta) + parvi (3 vuodetta) = **9 vuodetta**
- Tupa, keittiö, pesuhuone, pukuhuone, sauna, eteinen, avokuisti
- **Erillinen rantasauna (38 m²):** takkahuone, sähköistys, lämmin/kylmä vesi, suihku
- Varustelu: sama kuin Harjuranta + erillinen rantasauna

**Hinnasto 2026:**
| Kausi | €/vko |
|---|---|
| 3.1.–25.4.2026 | 670 € |
| 25.4.–13.6.2026 | 740 € |
| 13.6.–29.8.2026 | 870 € |
| 29.8.–31.10.2026 | 740 € |
| 31.10.–19.12.2026 | 670 € |
| 19.12.2026–2.1.2027 | 740 € |

Loppusiivous: 100 € · Liinavaatteet: 15 € / hlö

---

### 3. Vääräsaari
- Rakennettu 1992, pinta-ala 55/38 m²
- Ranta 15 m, matala hiekkapohja
- Olohuone + keittönurkkaus + makuuhuone (2 vuodetta) + levitettävä sohva + parvi (2 vuodetta) = **7 vuodetta**
- WC, lämmin/kylmä vesi
- **Erillinen rantasauna (25 m²):** suihku, lämmin/kylmä vesi, puku/takkahuone, ranta 15 m
- **Erillinen aitta:** 2 vuodetta
- Varustelu: sähkövalo, sähköliesi, jääkaappi/pakastin, sähkölämmitys, varaava takka, mikroaaltouuni, TV, radio, DVD, astianpesukone, kuivauskaappi, ulkogrilli, oma vene

**Hinnasto 2026:**
| Kausi | €/vko |
|---|---|
| 25.4.–13.6.2026 | 480 € |
| 13.6.–29.8.2026 | 600 € |
| 29.8.–31.10.2026 | 480 € |
| 31.10.–19.12.2026 | 450 € |
| 19.12.2026–2.1.2027 | 480 € |

Loppusiivous: 80 € · Liinavaatteet: 15 € / hlö

---

## Sivuston rakenne

Yksisivuinen HTML-sivu (`index.html`) seuraavilla osioilla (ankkurit):

1. **Nav** — sticky navigaatio (`#mokkit`, `#sijainti`, `#hinnasto`, `#yhteystiedot`)
2. **Hero** — koko näytön korkuinen aloitusosio, otsikko + tilastot
3. **Intro-band** — lyhyt esittely + yhteystiedot
4. **Mökit** (`#mokkit`) — kolme korttia, jokaisessa kuva + specs + hinta + "Katso tiedot" -nappi
5. **Varustelu** — 6 ominaisuuskorttia ruudukossa
6. **Sijainti** (`#sijainti`) — etäisyyslista + karttapaikkaholvi
7. **Hinnasto** (`#hinnasto`) — välilehtitaulukko kolmelle mökille
8. **Yhteystiedot** (`#yhteystiedot`) — puhelin + sähköposti
9. **Footer** — yritystiedot

Mökkikorttia klikatessa aukeaa **modal/popup** jossa täydet tiedot, varustelu, hinnasto ja varauslinkit.

---

## Design-järjestelmä

**Väripaletti:**
```css
--forest: #1a2e1a    /* Tummanvihreä — nav, footer, napit */
--pine:   #2d4a2d    /* Keskivihreä */
--moss:   #4a7c59    /* Sammal — aksentti, linkit */
--cream:  #faf7f2    /* Kerma — taustaväri */
--light-moss: #e8f2ea /* Vaalea sammal — features-tausta */
--text:   #1a1a18
--muted:  #5a5a52
```

**Fontit:**
- Otsikot: `Playfair Display` (serif, Google Fonts)
- Leipäteksti: `Inter` (sans-serif, Google Fonts)

**Tunnelma:** Suomalainen metsä ja järvi — tumma, lämmin, luonnonläheinen.

---

## Kuvat

Käyttäjä on ladannut kolme PNG-kuvaa mökeistä:
- `harjuranta.png` — Harjurannan hirsirakennusmökki ulkoa
- `kukkaniemi.png` — Kukkaniemen hirsirakennusmökki ulkoa
- `vaarasaari.png` — Vääräsaaren mökki ulkoa

Nykyisessä prototyypissä kuvat on upotettu **base64-muodossa** suoraan HTML-tiedostoon. Claude Codessa suositellaan siirtämään kuvat erillisiin tiedostoihin (esim. `/images/harjuranta.jpg`) ja viittaamaan niihin `<img src="images/harjuranta.jpg">`.

Alkuperäiseltä sivustolta löytyy lisää kuvia (sisätilat, sauna, laituri jne.) osoitteesta `https://www.mikkosenmokit.net/` — ne on lueteltu alla, mutta sivusto käyttää hotlink-suojausta eikä niitä voi ladata suoraan:

**Harjuranta:** `hr_ulk1i.jpg`, `harj_ulk2i.jpg`, `harj_sis2i.jpg`, `hr_sis2i.jpg`, `hr_laiti.jpg`, `hr_petii.jpg`  
**Kukkaniemi:** `kuk_ulk1i.jpg`, `kuk_ulk2i.jpg`, `kukkatupi.jpg`, `kukkaylai.jpg`, `kukkakeii.jpg`, `kuk_saunai.jpg`  
**Vääräsaari:** `vs_ulk1i.jpg`, `vs_talvi.jpg`, `vs_takkai.jpg`, `vs_lait1i.jpg`, `vs_mokkii.jpg`, `vs_sisi.jpg`

---

## Tehtäviä Claude Codelle

- [ ] Muodosta projektirakenne: `index.html`, `style.css`, `main.js`, `images/`
- [ ] Siirrä base64-kuvat erillisiksi tiedostoiksi `/images/`-kansioon
- [ ] Lisää lisää kuvia mökeistä galleriaan (jos asiakas toimittaa)
- [ ] Lisää oikea Google Maps -upotus sijaintiosioon
- [ ] Harkitse varauslomaketta tai linkitystä varausjärjestelmään
- [ ] SEO: meta-tagit, og-tagit, sitemap
- [ ] Optimoi kuvat (WebP, lazy loading)
- [ ] Testaa mobiiliresponsiivisuus

---

## Linkkejä

- Alkuperäinen sivusto: https://www.mikkosenmokit.net/
- Savonlinna: http://www.savonlinna.fi/
- Sulkava: http://www.sulkava.fi
- Lohilahti: http://www.lohilahti.net
