# brief 2026-12-10T04:14:11Z

## sources
adsb:partial: 4 point(s) failed, firms:ok, markets:ok, iran_fx:ok, news:partial: 4 feed(s) failed: Times of Isra, telegram:ok, safeairspace:ok, polymarket:ok, state_dept:ok, embassy_alerts:error: RuntimeError: no embassy feed rea, fcdo:ok, easa_czib:ok, faa:ok, portwatch_hormuz:ok, marad:error: HTTPError: 403 Client Error: Forb, official_statements:ok, ofac:ok, ioda_iran:ok, gdelt:error: HTTPError: 429 Client Error: Too , usgs_seismic:ok, notams:error: RuntimeError: no NOTAM source rea, foreign_advisories:ok, ais_military:error: TimeoutError: 

## ALERTS (verify before use)
- {"type": "easa_czib_page_changed", "snippets": ["date Revision date Valid until Subject/CZIB number More info 30/09/2026 16/11/2026 31/01/2027 Airspace of Saudi Arabia CZIB-2026-09-R2 Active view 22/07/2026 16/11/2026 31/01/2027 Airspace of Jordan CZIB-2026-08-R4 Active view 14/07/2026 16/11/2026 31/01/2027 Airspace of the Persian Gulf and Gulf of Oman CZIB-2026-07R4 Active view 08/07/2026 16/11
- {"type": "faa_page_changed", "snippets": ["rth Libya Mali Mexico Pacific Ocean Panama ​​​​​​ Persian Gulf and Gulf of Oman Russian Federation Saudi Arabia Somalia Syria Ukraine Yemen Panama Persian Gulf and Gulf of Oman The following acronyms are used to identify sources of information: NOTAM Notice to Airmen FDC Flight Data Center SFAR Special Federal Aviation Regulation CFR Code of Federal Reg
- {"type": "foreign_advisory_changed", "src": "Germany", "country": "Lebanon", "level": "partial", "snippet": null, "url": null}
- {"type": "foreign_advisory_changed", "src": "Germany", "country": "Saudi Arabia", "level": "warning", "snippet": null, "url": null}
- {"type": "foreign_advisory_changed", "src": "Canada", "country": "Qatar", "level": 1, "snippet": null, "url": null}
- {"type": "foreign_advisory_changed", "src": "Switzerland Iran", "country": null, "level": null, "snippet": " Access Denied Access Denied You don't have permission to access \"http&#58;&#47;&#47;www&#46;eda&#46;admin&#46;ch&#47;eda&#47;en&#47;fdfa&#47;representations&#45;and&#45;travel&#45;advice&#47;iran&#47;travel&#45;advice&#45;iran&#46;html\" on this server. Reference&#32;&#35;18&#46;875d1ab8
- {"type": "foreign_advisory_changed", "src": "Netherlands Iran", "country": null, "level": null, "snippet": " Reisadvies Iran | Ministerie van Buitenlandse Zaken | NederlandWereldwijd Ga direct naar inhoud Naar de homepage van www.nederlandwereldwijd.nl Ministerie van Buitenlandse Zaken Menu Home Familie Geld Gezondheid Identiteit Onderwijs Reizen Vervoer Werk Wonen Onderwerpen A-Z Contact Zoeken

## military air (ADS-B, 24h)
points: Gulf 98/9mil; Israel 26/1mil; Saudi/Qatar 17/3mil; Iraq/Kuwait 2/0mil; Cyprus 31/0mil; Ramstein 167/1mil; UK 115/1mil; Crete 9/0mil; Incirlik 35/0mil; Tehran 0/0mil; Al Udeid 107/17mil; Prince Sultan AB None/Nonemil; Muwaffaq Salti None/Nonemil; Diego Garcia 0/0mil; Akrotiri 37/0mil; Souda 6/0mil; Moron 22/0mil; Lajes 2/0mil; Mildenhall 105/1mil; Red Sea 0/0mil; Arabian Sea 0/0mil; Caspian/Baku 5/0mil; Ashgabat 0/0mil; Yerevan/Nakhchivan 6/0mil; Van/Tabriz rim None/Nonemil; Iraq-Iran border None/Nonemil; Basra/Khuzestan rim 4/0mil; UAE/Bandar Abbas rim 109/15mil; Muscat/Oman 88/15mil; Herat/Mashhad rim 0/0mil
baseline: tanker now 0 med 1; transport now 1 med 3; bomber now 0 med 0; isr now 0 med 0; gov now 0 med 1; bridge_ir now 3 med 2; mil now 20 med 8
- 12:52-12:52Z RRR7209 R135 (isr) UK
- 13:20-12:52Z TARTN38 A332 (tanker) UK
- 12:52-12:52Z ? K35R (tanker) Israel
- 12:52-12:52Z TARTN39 A332 (tanker) UK
- 13:20-12:52Z JDW828 C17 (transport) UK
- 13:20-12:52Z JIGSW97 A400 (transport) UK
- 12:52-12:52Z LION490 C30J (transport) Ramstein
- 12:52-12:52Z RCH5021 C17 (transport) UK
- 12:52-12:52Z GRZLY83 A400 (transport) UK
- 12:52-12:52Z ROF9142 C130 (transport) global:mil
- 12:52-12:52Z I2347 C27J (transport) global:mil
- 04:14-04:14Z RCH120 C17 (transport) Ramstein

## Iran airbridge & state flights (24h; IR/RU/CN/BY regs, heavy cargo types, sanctioned callsigns) — 5
global: {"mil": 16, "type/IL76": 2, "type/A124": 0, "type/Y20": 0, "type/IL62": 0, "type/IL96": 0}
- 04:14Z BRU8151 B738 EW-544PA [BY] BY-registered in region @30.039926,35.524017 alt 36100 trk 217.79 Israel
- 04:14Z SAY7305 IL76 RA-76822 [RU] heavy military/state cargo type IL76 (RU) @55.023926,82.776489 alt 1375 trk 260.47 global:type/IL76
- 04:14Z VDA1081 IL76 RA-76952 [RU] Iran-linked/sanctioned cargo or RU/BY/CN state callsign @None,None alt ground trk None global:type/IL76
- 12:52Z AXV9214 B735 EP-RBC [IR] Iranian-registered @41.060377,32.29531 alt 33975 trk 290.78 Incirlik
- 12:52Z SHI7359 B733 EP-FSL [IR] Iran-linked/sanctioned cargo or RU/BY/CN state callsign @40.850147,33.628027 alt 36000 trk 283.92 Incirlik

## government/VIP flights (24h) — 2
- 12:52Z MRT001 B737 5T-ONE  @23.683823,53.478595 trk 240.07 Gulf
- 12:52Z GAF464    @52.511902,9.004081 trk 166.25 Ramstein

## FIRMS: total 20, not oil/gas 2 (median 37.0)

## markets: vix 20.73 (12.3%)
iran fx: {"usd_rial": 2911000, "usd_toman": 291100, "emami_coin_rial": 2645300000, "emami_coin_toman": 264530000, "gold18_rial": 263428000, "gold18_toman": 26342800}

## official
- Hormuz transits {'date': '2026-12-06', 'total': 2, 'tanker': 1, 'cargo': 1} median 2
- StateDept: Afghanistan - Level 4: Do Not Travel
- StateDept: Egypt - Level 2: Exercise Increased Caution
- StateDept: Iran - Level 4: Do Not Travel
- StateDept: Syria - Level 4: Do Not Travel
- StateDept: Yemen - Level 4: Do Not Travel
- StateDept: Bahrain - Level 3: Reconsider Travel
- StateDept: Jordan - Level 3: Reconsider Travel
- StateDept: Lebanon - Level 4: Do Not Travel
- StateDept: Oman - Level 3: Reconsider Travel
- StateDept: Saudi Arabia - Level 3: Reconsider Travel
- StateDept: Kuwait - Level 3: Reconsider Travel
- StateDept: Iraq - Level 4: Do Not Travel
- StateDept: United Arab Emirates - Level 3: Reconsider Travel
- StateDept: Qatar - Level 3: Reconsider Travel
- StateDept: Israel - Level 3: Reconsider Travel
- StateDept: Pakistan - Level 3: Reconsider Travel
- StateDept: Turkey - Level 2: Exercise Increased Caution
- StateDept: Cyprus - Level 1: Exercise Normal Precautions
- StateDept: Romania - Level 1: Exercise Normal Precautions
- DoD releases: Joint Press Statement on the Seventh U.S.-ROK Nuclear Consultative Group Meeting https://www.war.gov/News/Releases/Release/Article/4672468/joint-press-statement-on-the-seventh-us-rok-nuclear-consultative-group-meeting/
- quake M4.3 10km 51 km WNW of Darreh Shahr, Iran 2026-12-08T23:29:30Z
- IODA Iran: {"events_48h": [], "bgp_latest": 41487, "bgp_median_48h": 41501, "bgp_drop_pct": 0.0}
- GDELT: null
- Advisory {"src": "Germany", "country": "Iran", "level": "warning", "modified": "2026-10-29T14:28:09Z", "changed_since_last_check": false}
- Advisory {"src": "Germany", "country": "Lebanon", "level": "partial", "modified": "2026-12-09T16:00:47Z", "changed_since_last_check": true}
- Advisory {"src": "Germany", "country": "Saudi Arabia", "level": "warning", "modified": "2026-12-09T15:49:09Z", "changed_since_last_check": true}
- Advisory {"src": "Canada", "country": "Qatar", "level": 1, "text": "Exercise a high degree of caution", "modified": "2026-12-09 12:23:37", "changed_since_last_check": true}
- Advisory {"src": "Switzerland Iran", "changed_since_last_check": true, "snippet": " Access Denied Access Denied You don't have permission to access \"http&#58;&#47;&#47;www&#46;eda&#46;admin&#46;ch&#47;eda&#47;en&#47;fdfa&#47;representations&#45;and&#45;travel&#45;advi
- Advisory {"src": "Netherlands Iran", "changed_since_last_check": true, "snippet": " Reisadvies Iran | Ministerie van Buitenlandse Zaken | NederlandWereldwijd Ga direct naar inhoud Naar de homepage van www.nederlandwereldwijd.nl Ministerie van Buitenlandse Zaken Menu Ho
- civil traffic vs same hour: 

## polymarket
- Will Benjamin Netanyahu be the next Prime Minister of Israel?: {'Yes': '0.022', 'No': '0.978'}
- Will the U.S. invade Iran before 2027?: {'Yes': '0.029', 'No': '0.971'}
- Will Avigdor Lieberman be the next Prime Minister of Israel?: {'Yes': '0.008', 'No': '0.992'}
- Will Gadi Eizenkot be the next Prime Minister of Israel?: {'Yes': '0.97', 'No': '0.03'}
- Will TIME’s 2026 Person of the Year fall under Iran / Middle East?: {'Yes': '0.0195', 'No': '0.9805'}
- Will Naftali Bennett be the next Prime Minister of Israel?: {'Yes': '0.0005', 'No': '0.9995'}

## news (multi-source first; outlets count)
- [14] Iran-backed Houthi rebels strike skyscraper in Saudi capital | WUFT, seMissourian, Hürriyet Daily News, Toronto Star | https://news.google.com/rss/articles/CBMipAFBVV95cUxPbFg5RjZFT2UySk9wR3ZYbEJRUTJfUkJvc1R2SHUtWUFTQ2oxNi1sTnZZaGEtR0ZqRmJSSTU3RFdOR1l1ZE9YSXJ2U1ZyZTFUWEJLbXY0UHViZTA5SnFfdFRMSGJHMjJyblpMc240ZzhtRFJSdWJjSTkwQkY2ZGlodU1TeXVHdGl1OUdtZ00tRnhuOXJOUmhDZVBlVGVKTTJubzZYSg?oc=5
- [6] Houthi Strike on Riyadh’s Kingdom Tower Injures 13, Saudi Officials Say | https://houseofsaud.com/, Madhyamam, National Herald, Arise News | https://news.google.com/rss/articles/CBMiekFVX3lxTE03ME9WTWVJeDBCS1EyVDFDV3pMQVk3QldqTkNlR3c5T2NZc1JlSXpqbGJrVlpULWVuNzdrQzBfcVM2cEROYm5RWGUtMW1lSU1TTEZaMFZBNENDSkhQWEtZanJJU1E3YlN0ZkxjZEo3SnB1cDFBLUZxVHRB?oc=5
- [5] Iran negotiator says he ordered US warship strike amid Vance talks: 'Target immediately' | Fox News, WFIW, WWBL, New York Post | https://news.google.com/rss/articles/CBMiqwFBVV95cUxPY0xybXN5d1RxSGwzYjNfSG9hUmRhdTkwUWdKVHlyOFJubnlwT29sTldkbEZHVkNKQjFDSWpfdDZUd01EdGd6S2ttY2hCU2c3YXpjbFJfd0owVlpLakwzVlNyOVRHeGlOdlZWNzgteWhqdUdxZEtOd053c2lZX0lwbFhoV1ZvSjI3WC14WGx6cFNnLTRRUkMxSG8teWtHdVA0VllnM2xHelp5eWvSAbABQVVfeXFMTU1iUVMtMzc3WkpGWDdUcU81QXRYenRiV3dVWHV1d0RWSVZjaXl3YUg0QkVwd29qRHlKS1FsWEVRZEtQS3FsUlkzWjg5MUFBLVRrUDM2UDh0cDc4SnlpYzBpM1M0dUdCdkVKY3o4T2xhaC1ZU1ZNSTBTQWFRZ19uaXJGNlBmM0xDZnBZcjBGNlRHNWp4N3B0akp4dzRocnJMZFNWVnh1enlLZGhuMWNPeHY?oc=5
- [5] Tower in Saudi capital damaged amid Houthi missile attacks | Yeni Safak English, The Malaysian Reserve, The Business Standard, UA.NEWS | https://news.google.com/rss/articles/CBMingFBVV95cUxOWjVzVVRCdjg5VXdDMGs5UDVBTEdnaW5RMktCQ29rbVZBQ0NmdjhKcEdqMlR4TzZJTFM0SGp6UHJ1OGV6eDdWX2pYX0NlSy1Pa21KN0VqSlJRenBsbDRhZFZwWmtWSzlrbGJDaDFiY1RXcXN5clFKOHBSX0pjay15VE04OW9pdUo4M0R1am4ydklxMGthc293bVRnZXBPZw?oc=5
- [4] Navy says aircraft carrier strike groups reported 14 suicides this year | WTOP News, CP24, ETV Bharat, 1News | https://news.google.com/rss/articles/CBMirgFBVV95cUxPT0ZyNlJtMklzZmZMbUNYbHpScFFhWlJ1WVlvaE1IUHpKOWd2U0hndUgzQk9kNDJtOURnVmptcGtQek9SLUlRaW9QUUhzRFVGSEg4cWkzMm9CbjlQa0gybm5kQnk2TFJVUVlVOGhfZy1pSnVwSy1rM3VRc1RldFpEZFZYdFpKbGZXN1NEWFBsX1ZnOFRCNDFEZWdsQ0hoN3NLRlBQTnN3ZW9EV2dYRHc?oc=5
- [4] Iran behind cyber attack on British company, says security minister | The Telegraph, The Independent, Yahoo News UK, The Guardian | https://news.google.com/rss/articles/CBMirAFBVV95cUxNaHBOS0FLUGVLanMyNmJidWZYeGVzbXlXMWZSRWUtMXp6Z2NqN3picVpuTy0wZzhiczQ4Zk5lWDZnNllVVTlWZzN5NmpaR1dQeXdyekk0VVFFNkhEai1lR3JKWHNmZGFIVmxvQnpvSFplSmlNY1hYS216TmR1T0k3RjdOdkp4Z2pPRGlVTld3ZzhkbktXai0tdnZUTmJwM2Y1NWVPeXRVSUp6M0Rk?oc=5
- [4] Iran’s supreme leader warns of US-Israeli attempts to sow discord among Iranians | Anadolu Ajansı, ASHARQ AL-AWSAT English, Naharnet, Middle East Monitor | https://news.google.com/rss/articles/CBMiwwFBVV95cUxQcl9SdWNpUGZEVTZPOGpWb2ZETEZJd01QVzVIaDY4aWp2bXpodGpRMS10Q1h1amxJOThMek9uTFM5cVNnYjEybm5VdWpkNTliSDRTcGN0dkMwd280cmhFc1ZkQ2lEUGNyM0UwT3hFS1Y0WG9mcHY2cjQyT2NuNy1mUDJ1VXdMZUZFX3B0MGJQaXF3SmZYMS1HYVVfUUpZaFl0V0VJRU5vZTY5V0IyREo1eFJIYU82UktyTXp1RUlMeGVuQmM?oc=5
- [3] Qatar condemns Iran’s attacks on gas carrier ‘Umm Slal’ | Al Jazeera, El-Balad.com, Daily Voice Of Asia | https://www.aljazeera.com/news/2026/12/8/qatar-strongly-condemns-irans-attacks-on-gas-carrier-umm?traffic_source=rss
- [3] Saudi Arabia reports 13 wounded in Houthi missile strike on iconic Riyadh tower | The Times of Israel, Inshorts, Roya News | https://news.google.com/rss/articles/CBMirwFBVV95cUxQaWh0bDRCZjdYUHVhZnAtY2w3R3hfZ2lCU3Y2VWg1QXctLUktcW9EVFQ0LXVXbHJNZTNFNnlEMU1hUDZSWVY5cEtqQVEwZWR2NEJXTnhRcFByMEZtdHROUnRtc1NlYzJrb0ZDcGZVY1RUOVUxT0h1WTJ0NWxYTmtwOUlUc3Jnck53ZWFwN0d6QjF3Szl6eUpxQlVhWW5PZl96NFh2WGxkT0hwZWhqZzBj0gG0AUFVX3lxTE0xQWt0QlVsdnV0ZnI2VU51OGV1UGkxdVVQTlRtR3FEWE9GNE5ReUM4UGdISFZJZTFERXFWS1R1UUxERHZZN0FiRmFfZ0FSR0FieU81RVM0QkFWWXRlZVRHc1VXYUZicUZRc0hiNVRrNHQ1RldjMFF0VXZXNnczeEtkNnlqS2xtOW0xb3A0Nl80VEdULTdyLXFmZnAydzNLbFZyVTFiY0NRYmNsRUlEMnBiSG5jRA?oc=5
- [3] Trump hints at possible US strike on Iran nuclear site | Egyptian Gazette, UA.NEWS, Roya News | https://news.google.com/rss/articles/CBMilAFBVV95cUxNcjJ3UmxXZ0w3SzJFaExscllmVG9pbjJiT2swcERtb2JaSHFST0JFLXotejlzajNxRUZoV2lRdFJmLW1PNGtsd0pITXBFVW1MQ1VFMi02VHBLUlhvQmF0NHJicURfOHJIVUM2VC1XTzRrTWxDT1hpWFljSV9KcEx6V0hfTExvc2RGb2o1RlhEblBYU0xl?oc=5
- [2] Iran Update, December 8, 2026 | Institute for the Study of War, United Against Nuclear Iran | UANI | https://news.google.com/rss/articles/CBMihAFBVV95cUxNX3dpRGhEaDhINVRlaDZvTjQtTllqZkxxR2JiYmtSVWpGTUV1cF94Q1pKX3RqblNsU2NpdFJSTW9iNi1BMmlYRF9hZXkwclItRnhOdDJaZmtES0o2Z3dGWTZfeTJrS09vMWFuRDVkMGhBR1NtcEtWWW9fdDdSOG82SnhtbXk?oc=5
- [2] Israeli man sentenced to almost five years in prison after having contact with an Iranian agent | The Jerusalem Post, Haaretz | https://news.google.com/rss/articles/CBMiXEFVX3lxTE94Qll5OGVwdTY0SVFqeUlQaVkyaVlvemxzamx2dVhTYThId0pSSlp2em1NS2ZlR2Y4OTZwdkg3dlE4cl9BcXUwVENJSHNEc2U0eU5WRUpreU1HcTlK?oc=5
- [2] CENTCOM says 4,500 commercial vessels have transited Hormuz under US protection | Iran International, NewsBreak: Local News & Alerts | https://news.google.com/rss/articles/CBMiTEFVX3lxTE50bG9id2VnMmlZUkZwcUdiWFVrZkZXNHFYX2QxQXZOS01SX1BfN2xkLUYtSEhZbER5dkFyOWM0RnU3NHN2aHVmdG5peFQ?oc=5
- [2] Houthi Missile Damages Riyadh Kingdom Centre Tower | Limapagi, The Insight International | https://news.google.com/rss/articles/CBMib0FVX3lxTFBTcWFpbjVYTmhlU21URmFaWkY4a2dfSjZPb29wbHBxUG0wZjM5b3Y4RmVLMHFzc3pTeng4RUpNWDFuSVdQRU1sczBTMXdRSDRwTDctd1ZMblFfcTIzRW5nV0FVSTlKS01oemVobUtXSQ?oc=5
- [2] On eve of govt vote, Netanyahu says Israel must topple Iran’s government | Al Arabiya English, L'Orient Today | https://news.google.com/rss/articles/CBMiygFBVV95cUxOcVU4OVlpUlFEb3plX2VtR1RRS2VzYnUydzhRQU5Mbm1pR0NfOEx4ODZ0aVRjOF9iOFN1c0dNX0JXY05RdTVWdFdxR0NrVGNvWWp4RlRxRzY0VU5CQm8teU9TVHA0T2x2aWNnbUxZOV9VVGNKYm5ETjdHX3FZRmstR3lUdVk0QV95LS1KNWJiaW50a2lkbk9QQTdaRlI4NzJiWXZ3MUdRQlRLUmQxYWctR3NpVW40SVdpek15X3RUYUxROEtkSk1jRnR30gHPAUFVX3lxTE16TVc3LUFHVUtKR2dHVHk5NzVmUmZyUGxmNHlSM3J3SE5QMEV0bnVjNmQ2YTFSLVRPbjdEckpEa0R5cncxRlpfNlQ4Y3VHanBsWDNWRWlLQS1RNTlTMTN6TGRSdDRUUVFnZjhmLVhfbGdpSEtrS2JqUjh4b24xXzlycVl6T0RwYkVuNWxDbGx1eGVBaml4NGFXdDJYc2h0N0pRSURlUl9EWFRCci01aXZSSFd2OGNwZ01TNWhoOUhFanBwWWJQUmttRUxLWUhTRQ?oc=5
- [2] Trump rejects Democrats' calls to end Iran war: We're in the process of winning | Israel National News, Breitbart | https://news.google.com/rss/articles/CBMiWkFVX3lxTE9GZlJJZE02N3VJZElqMjBlMUtPYWNWTk9seWE4elMwRDB6RXpCSk9YQ08xUWk2OF9qTnM3WmZOdVEyTFZnSkRpWVpMa1VRcTdENWt3M0QzTy1tZw?oc=5
- [2] Two oil tankers catch fire in Strait of Hormuz | Breakingthenews.net, Apa.az | https://news.google.com/rss/articles/CBMilgFBVV95cUxQU3A0M2M2LWYtUXhBd3NRLU1HQThxam53Ni13dkV0dTVDUnZsRVNkQ05UZkxxWnJMd041bldmaHdxR2ZjMVk1QUxKdnZkUmxhTjZJRWJJTkdCOE12dFNIUEljWGZfYWhVSzhvNEN3YnhFQ201dGxhc2FvUFNmV2cwQmZmZHVndW9NN2JrMG1VTEt1RmlhX2c?oc=5
- [2] Before Iran War, Top Commander Pushed for More Planning in Secret Message | The New York Times, Free Malaysia Today | https://news.google.com/rss/articles/CBMic0FVX3lxTE9Ibmg1YXpaS01aTFdCM21Dd1NUcjNhU0UyMkRaSnhidFk5WG1iWmlrWWFuU1dSSFE1eVZZUUp0YW9kMjUyc3ZudlBUbXloWkluay04aWFOZkNlZFJSZGJUSWxiY0E0d1R6QUQxa0VTOGNKLUU?oc=5
- [2] IAEA chief says agency can no longer account for Iran’s enriched uranium stockpile | Iran International, Fox News | https://news.google.com/rss/articles/CBMiUkFVX3lxTE1MR2dHenZXM3FOTlMyZXlLa3o2RWxFSWhqRDJleFMwT3pnMy1mOE9UcnZtTnlmSkw2aWlCWC1nTGp6ODRtbm5Uc1lNVEVOMW0zakE?oc=5
- [1] Trump Casts Doubt on Iran Talks | Arms Control Association | https://news.google.com/rss/articles/CBMifkFVX3lxTFBBLWZTU0JwT1kyelY2NUgxMl8yOGFEVXRjLWEzVkZpdF9hTHQzRS0yWWlfSm5RdFotUVpCWlduWVBlelVfd0dheTU4YW5OWk0zSkFhNkN3SnpDS1dYcGE1VVJKNV9FV3lDZmE5OXBuVlpTcTdNdUtYbWoxaFN3UQ?oc=5
- [1] Beirut roads reopen after ninth and largest day of Hezbollah protests | Al Jazeera | https://www.aljazeera.com/news/2026/12/9/beirut-roads-reopen-after-ninth-and-largest-day-of-hezbollah-protests?traffic_source=rss
- [1] تعطیلی سراسری در ایران برای صرفه‌جویی در مصرف انرژی | BBC Persian | https://www.bbc.co.uk/persian/live/c63rg247w87pt?at_medium=RSS&at_campaign=rss
- [1] US War on Iran, Day 286: Houthis Strike Towers in Saudi Capital Riyadh | EA WorldView | https://news.google.com/rss/articles/CBMioAFBVV95cUxPdDRjeWpLRTBCVVN5T1BLREczZ2VkTmtRWlFsYmRjbHN2ZExoaGdpUUhHd3cta0hsRkRfV05BU0V1cWxyZm9Oc1lwaDJFUmVTNjA4dFB5MThQWjF3MjJDMkdXVVl4LVVhVjlTcG5uUE41REo1cG9jdTZHNzNBSEpmZmxxSlIwZlFGaG4wcGxTUUtpamd3aFRSTTZkb0hXUzIx?oc=5
- [1] Craig Murray Smokes Hookah at Bandar Abbas, Cites Invitation From Iranian People: 5 outlets compared | NewsCord | https://news.google.com/rss/articles/CBMi4AFBVV95cUxQRmprRm55UE5RM2UzcVcxSWtpLWVaZ2o4NVVZbG9sTmd0UFVVNHROMTR2eWJoM1BSTnJtSmZZNkVYSk9rM0U1bUhXTTBabXN5RjZyYXA3RFNoODV3UFNKaFFCQ3paa0VLQXFjTkoxWFVjV3FMM0xocFVFaUNZT0x1SzByUk9fQzZsTGxVRndXeUFTTmdjTkhwTEZMSnNHbmNFeGRRVkpRSi1LRXI3TVBpRnpDY3FLS3dsbjhkRjhMMUtHNnJaTHhCM21wWUJ6R3FoNy04dERYLVJzZ3NlRlRBVg?oc=5
- [1] US Secretary of State Rubio calls for immediate 90-day ceasefire in Sudan | Al Jazeera | https://www.aljazeera.com/news/2026/12/10/us-secretary-of-state-rubio-calls-for-immediate-90-day-ceasefire-in-sudan?traffic_source=rss
- [1] Hezbollah supporters clash with riot police on ninth day of protests | Al Jazeera | https://www.aljazeera.com/video/newsfeed/2026/12/10/aje-onl-nf_hezbollah-supporters-clash-with-riot-police-day-9-091226?traffic_source=rss
- [1] Iran war live: Trump says US is ‘winning’, cannot ‘quit’ war with Iran | Al Jazeera | https://www.aljazeera.com/news/liveblog/2026/12/10/iran-war-live-rubio-says-economic-pressure-against-iran-will-continue?traffic_source=rss
- [1] Colombia’s president says drone attack targeting his helicopter killed one | Al Jazeera | https://www.aljazeera.com/news/2026/12/9/one-killed-in-drone-attack-that-colombian-president-says-targeted-him?traffic_source=rss
- [1] نتانیاهو در آستانه رای اعتماد به کابینه آیزنکوت: برای حفاظت از اسرائیل، حکومت ایران باید سرنگون شود | BBC Persian | https://www.bbc.co.uk/persian/live/c6qj51lrr50gt?at_medium=RSS&at_campaign=rss
- [1] آنچه گذشت؛‌ سپاه از افزایش تولید موشک در ایران خبر داد | BBC Persian | https://www.bbc.co.uk/persian/live/c63rg247w87pt?at_medium=RSS&at_campaign=rss
- [1] US Democrats divided over push to cut Iran war funding as shutdown looms | Iran International | https://www.iranintl.com/en/202612105918
- [1] Iraq’s push to disarm Iran-backed militias meets resistance | Iran International | https://www.iranintl.com/en/202612094498
- [1] Iran extends school closures as US touts impact of blockade | Iran International | https://www.iranintl.com/en/202612093376
- [1] Tehran's billboards preach frugality to struggling residents | Iran International | https://www.iranintl.com/en/202612099926
- [1] British-Iranian taxi driver accused of spying for Tehran appears in court | Iran International | https://www.iranintl.com/en/202612097194
- [1] Iran sees new risks in prospect of Eisenkot-led Israel | Iran International | https://www.iranintl.com/en/202612094577
- [1] US campaign to choke off Iran's overseas funds faces crucial test | Iran International | https://www.iranintl.com/en/202612091774
- [1] Canada’s LNG Boom Could Bring More Than 1,200 Annual Tanker Transits to Northern BC | gCaptain | https://gcaptain.com/canadas-lng-boom-could-bring-more-than-1200-annual-tanker-transits-to-northern-bc/
- [1] Sweden Releases Suspected Shadow Fleet Tanker After Seven-Month Detention | gCaptain | https://gcaptain.com/sweden-releases-suspected-shadow-fleet-tanker-after-seven-month-detention/
- [1] Iran’s Sanctions-Busting Oil Trader is Off Death Row and Back in Business in London | gCaptain | https://gcaptain.com/irans-sanctions-busting-oil-trader-is-off-death-row-and-back-in-business-in-london/
- [1] France Eyes Conventional Medium-Range Ballistic Missile Capability | The War Zone | https://www.twz.com/land/france-eyes-conventional-medium-range-ballistic-missile-capability
- [1] Germany Revives Army Air Defense Force To Counter Drone Threat | The War Zone | https://www.twz.com/land/germany-revives-army-air-defense-force-to-counter-drone-threat
- [1] Pentagon adopts ‘incorrect targeting,’ retires ‘friendly fire’ after F-16 shot down | Defense News | https://www.defensenews.com/commentary/2026/12/09/pentagon-adopts-incorrect-targeting-retires-friendly-fire-after-f-16-shot-down/
- [1] US Air Force needs multiple large combat drone designs for different missions, general says | Defense News | https://www.defensenews.com/industry/techwatch/2026/12/09/us-air-force-needs-multiple-large-combat-drone-designs-for-different-missions-general-says/
- [1] US Army ‘absolutely failed’ to learn Ukraine’s counter-drone lessons, experts tell Congress | Defense News | https://www.defensenews.com/global/europe/2026/12/09/us-army-absolutely-failed-to-learn-ukraines-counter-drone-lessons-experts-tell-congress/
- [1] France starts work on ground-launched deep-strike ballistic missile for 2035 | Defense News | https://www.defensenews.com/global/europe/2026/12/09/france-starts-work-on-ground-launched-deep-strike-ballistic-missile-for-2035/
- [1] ترامپ: نمی‌توانیم نیروهایمان را از جنگ با ایران بازگردانیم؛ شاید به کوه کلنگ حمله کنیم | Euronews Persian | https://parsi.euronews.com/2026/12/10/trump-cannot-bring-troops-back-from-iran-war-may-attack-pickaxe-mountain
- [1] روبیو: تغییر رژیم در ایران لزوما سیاست آمریکا نیست؛ فشار اقتصادی بر تهران ادامه دارد | Euronews Persian | https://parsi.euronews.com/2026/12/10/rubio-regime-change-in-iran-not-necessarily-us-policy-economic-pressure-on-tehran-continue
- [1] فدرال‌رزرو آمریکا نرخ بهره را بالا برد و از افزایش‌های بیشتر در ۲۰۲۷ علیرغم درخواست ترامپ برای کاهش | Euronews Persian | https://parsi.euronews.com/2026/12/09/federal-reserve-raises-rates-and-signals-more-hikes-in-2027-despite-trumps-call-for-cuts
- [1] پوتین بر تصرف کامل زاپوریژیا تاکید کرد؛ چالش تازه در مسیر تلاش‌های آمریکا برای صلح | Euronews Persian | https://parsi.euronews.com/2026/12/09/putin-russia-zaporizhzhia-territorial-demands-us-ukraine-peace-talks
- [1] زلنسکی به پاریس می‌رود؛ تقویت پدافند هوایی اوکراین در دستور کار دیدار با ماکرون | Euronews Persian | https://parsi.euronews.com/2026/12/09/macron-zelenskyy-paris-meeting-ukraine-air-defence-russian-attacks
- [1] اقتصاد ایران زیر فشار سنگین جنگ و محاصره؛ ساکنان بندرعباس از تنگنای معیشتی و امید به صلح می‌گویند | Euronews Persian | https://parsi.euronews.com/2026/12/09/iran-economy-under-the-heavy-pressure-of-war-and-blockade
- [1] شهروندان تهرانی در مورد تعطیلی سراسری چه می‌گویند؟ | Euronews Persian | https://parsi.euronews.com/video/2026/12/09/iran-tehran-schools-banks-closed-energy-crisis-shortage
- [1] Three Good Reasons Why the War in Iran Might End Soon | Slate | https://news.google.com/rss/articles/CBMikgFBVV95cUxQeGRFNW9pbnFoUG9fRWk0MDltTkxGc1NleHd0eFF2cjhpT0tDRDJjaXNHaEFkSXJFbFUxOS1vN3pZN2xQZmVGcUdpU0xnckhoMGYtMF9vNnVzbEk0WXBrOTAwN3RsTGQ0c0lTem02bjZsQUtQbk1mQzhXVHBRdUMtbkt1N3VGWmlpM1FQaVBVVDU4QQ?oc=5
- [1] Trump teases US attack on Iran's Pickaxe Mountain nuclear site at White House Hanukkah party | The Times of Israel | https://news.google.com/rss/articles/CBMi0wFBVV95cUxOTGg3SFNqSnhjdHVFU0JKUS1wejd4eUc4RklyaVJJNVl4djlnMWhDUFhvbUdEbktlWGxhWndHd3J3TXZCNzZnSlR4M1hMN1ZacF9GdDJwcHI5TVNyOF9iRm91a2t2d0oxcDBwV010Uk1hXzJ4Q1NzWm9QN1E5Z2pBZl82LW9vc1FGUWZOUy01WFNQY0NJeEtpWE1lUHB3V3FrQzdHTkFIOFQwQnpEdWpUZVhLaFo0WVU5aTRSNmkxVmNsZ0VmTUdaT3JqSjBUYXpSTnZJ?oc=5
- [1] Donald Trump says US could continue Iran strikes at Hanukkah reception | The Jerusalem Post | https://news.google.com/rss/articles/CBMiX0FVX3lxTE1GSTlYdmJRNVJhbU5qS08tQkc2a3BMelBsNzJ5TnNsMmpCam4xUEFydm96a3phRktrOFh4eGRWYlFUUXZvWG8xczVRYXMweUJpMER4V0pqRWVPdHFqSW04?oc=5
- [1] The Iran War Faded From the Headlines. On the Ground, It’s Widening | U.S. News & World Report | https://news.google.com/rss/articles/CBMisAFBVV95cUxQMzd6OUdqSUNaMkxKUmRxR1lwaGg0WHh6X1F1VWRGZmo5Q3NQWmFmOVhYLVZ0NHRQZ1ZuU1N2dHN3bnlXakJrdXM1Z09vTkJ4Yk5LMktTRFZ4ZFJ4dmVTcTV4ZXdvWk05OUtzVUsxYWVodjY1cWh5VlpvSUg2cUxOdm1JRjh6TEVidmNBaUVjNGlabnNkWVBsb005NGRPTm03dXRIWjVYMlVWSHpZYTQzQw?oc=5
- [1] Middle East latest: Saudi Arabia releases images of damaged Kingdom Tower after Houthi strikes | The National | https://news.google.com/rss/articles/CBMivAFBVV95cUxQZlRQRk1fSi11LWMwdzZpZ2p3SXlHYnJla3ZjMkM5cC13TXJwdmdaSnNlU2dGZWoxYkJzU1oySlVMcUo0VldZTU15U21mOEV0czUwZWtmZ0ZyLUtITTN4SUdiOEl4MnFpa2Y2WlhqbTExTklrUDBnb1VZSUdaVnk1ZDhraGhpbTlmbnRlMS1UMGN0VlFTWnpablZzenJuRTBHTDNmcDhHcVNycUxwX3BIUm9VaEpJYlVMNG5yWg?oc=5
- [1] Britain links Iran to global cyber attack that disrupted UK company | National Security News | https://news.google.com/rss/articles/CBMirgFBVV95cUxQSDFQR2cxZ0g2cVdES0lvb3l4N0RnQnJSeVRKR3VnU3F4U2ltbTB1LVg3dExqaWhSMndKWVpWRXVMN1JxSy1VWXBjMVYwSTNYd3ZROFVCTkpJU3dIOUZXb0hpemVuSWMzSmg3cmNjeXU2dEJaak9zVkwzMFRQdFBjaTYxT2ZRZ2R4eUVtVGM5R1BELWh3R3JmN2w2bFpRTFBfeHZ1Y1pQR2ZDZHQwYVE?oc=5

## geo (auto-located kinetic reports, UNVERIFIED keyword+place match; check date/source; conf u unless confirmed)
- 2026-12-10T04:14:11Z تنگه هرمز (26.57,56.25) drone x1 news:X: 🇺🇸🇮🇷 Underwater drones are now the only thing clearing Iran's mines from the Strait of Hormuz... Acting Navy Secretary Hung Cao told the Reagan National Defense https://news.google.com/rss/articles/CBMibEFVX3lxTE1RRVZPNFBYMlBPbnlCRUdKQTROVmFWUGUwdFhLU1NmR2xoamNHVFMwQXdPa24teTZkQlJQWW5JS1hDOUtzdlNBUHdfbTBjSHhZeExWQkJkeFZnSmhXWTFiV2lsZmZ3b1dTVkVSQQ?oc=5
- 2026-12-10T04:14:11Z ریاض (24.71,46.68) strike x1 news:Facebook: The New York Times. . A Houthi strike hit Kingdom Tower in Riyadh, the Saudi authorities said, injuring at least 13 people. It was the latest in a string of att https://news.google.com/rss/articles/CBMiowFBVV95cUxNLWljUkV6X2JIaDNDOFRteFBueUhkV1lfZk9vQVQ5WDB6b1B0SGJrME1Cd01PWmRrUklBbTd5X2NtWmpqdC1uaUlyR0N4cWRYWktiakF0SFRTVjhtai14R3B3YzhTWktoei1VY1ZhQkJxNkZjMXpWYWtQWmhReTFWMjFhV0lKdzE2TF9hT2RxVGROTGdUbGdLNXd2R0pIRGdjQktr?oc=5
- 2026-12-10T03:00:40Z صنعا (15.37,44.19) strike x1 tg:presstv: Watch: Moment Saudi airstrikes hit Al-Khamsin Hospital's neonatal unit in Sana'a. Video: Alforgan @PressTV https://t.me/presstv/218202
- 2026-12-09T22:22:06Z بیروت (33.89,35.5) explosion x1 tg:bbcpersian: 🔻 امروز‌ در نهمین روز تظاهرات طرفداران حزب‌الله، معترضان از صبح زود در بیروت و برخی شهرهای دیگر لبنان از جمله بعلبک در شمال شرق و صور در جنوب این کشور راههای اص https://t.me/bbcpersian/297149
- 2026-12-09T21:15:12Z جاسک (25.64,57.77) missile x3 tg:shin_persian: Shin ✓ @hey_itsmyturn Missile launched from Jask toward the sea @ 2112Z Hormozgan Province, Iran [Delayed Post via FromIran · 120-second delay] https://fromiran https://t.me/shin_persian/13657
- 2026-12-09T19:50:22Z کرمانشاه (34.31,47.07) explosion x1 tg:jamarannews: 🔴 صدای انفجارهای کنترل‌شده روز پنجشنبه در کرمانشاه شنیده می‌شود 🔹 روابط عمومی سپاه حضرت نبی اکرم (ص) استان کرمانشاه از اجرای عملیات فنی انهدام مهمات عمل‌نکرده د https://t.me/jamarannews/565565
- 2026-12-09T17:31:01Z تنگه هرمز (26.57,56.25) explosion x1 tg:geopolitics_prime: 🇮🇷 Two oil tankers catch fire after explosions in eastern Strait of Hormuz - IRGC Both vessels tried to pass through the strait covertly via unauthorized routes https://t.me/geopolitics_prime/78937
- 2026-12-09T17:10:06Z جاسک (25.64,57.77) missile x2 tg:shin_persian: Shin ✓ @hey_itsmyturn 2 missiles launched simultaneously around Hara Forest, Jask 20:35 local | 1705Z Hormozgan Province, Iran [Delayed Post via FromIran · 120- https://t.me/shin_persian/13648
- 2026-12-09T12:52:03Z ریاض (24.71,46.68) missile/strike x2 news:The Times of Israel, Inshorts, Roya: Saudi Arabia reports 13 wounded in Houthi missile strike on iconic Riyadh tower https://news.google.com/rss/articles/CBMirwFBVV95cUxQaWh0bDRCZjdYUHVhZnAtY2w3R3hfZ2lCU3Y2VWg1QXctLUktcW9EVFQ0LXVXbHJNZTNFNnlEMU1hUDZSWVY5cEtqQVEwZWR2NEJXTnhRcFByMEZtdHROUnRtc1NlYzJrb0ZDcGZVY1RUOVUxT0h1WTJ0NWxYTmtwOUlUc3Jnck53ZWFwN0d6QjF3Szl6eUpxQlVhWW5PZl96NFh2WGxkT0hwZWhqZzBj0gG0AUFVX3lxTE0xQWt0QlVsdnV0ZnI2VU51OGV1UGkxdVVQTlRtR3FEWE9GNE5ReUM4UGdISFZJZTFERXFWS1R1UUxERHZZN0FiRmFfZ0FSR0FieU81RVM0QkFWWXRlZVRHc1VXYUZicUZRc0hiNVRrNHQ1RldjMFF0VXZXNnczeEtkNnlqS2xtOW0xb3A0Nl80VEdULTdyLXFmZnAydzNLbFZyVTFiY0NRYmNsRUlEMnBiSG5jRA?oc=5
- 2026-12-09T12:52:03Z ریاض (24.71,46.68) strike x1 news:https://houseofsaud.com/, Madhyamam: Houthi Strike on Riyadh’s Kingdom Tower Injures 13, Saudi Officials Say https://news.google.com/rss/articles/CBMiekFVX3lxTE03ME9WTWVJeDBCS1EyVDFDV3pMQVk3QldqTkNlR3c5T2NZc1JlSXpqbGJrVlpULWVuNzdrQzBfcVM2cEROYm5RWGUtMW1lSU1TTEZaMFZBNENDSkhQWEtZanJJU1E3YlN0ZkxjZEo3SnB1cDFBLUZxVHRB?oc=5

## telegram (relevant)
- 2026-12-10T04:15:58Z @iranintltv: فایننشال تایمز گزارش داد مقام‌های نظامی آمریکا و مسوولان صنعت انرژی در نشستی پشت درهای بسته در لندن، از مالکان کشتی‌ها و شرکت‌های تجاری خواستند شناورهای بیشتری را از تنگه هرمز عبور دهند. این نشست به م https://t.me/iranintltv/370846
- 2026-12-10T04:01:09Z @farsna: بازداشت ۵ عامل مرتبط با «گارد جاویدان» در چالوس 🔹 سپاه کربلای مازندران: پنج نفر از عوامل میدانی مرتبط با سرپل سلطنت‌طلب وابسته به گروهک موسوم به «گارد جاویدان»، در شهرستان چالوس شناسایی و بازداشت شدند https://t.me/farsna/479194
- 2026-12-10T04:00:40Z @irna_1313: سناتور آمریکایی: نمی‌خواهم چک سفید امضای دیگری برای ادامه جنگ با ایران بدهم 🔹 روبن گالگو، سناتور آمریکایی اعلام کرد به «لایحه جامع» سنا که با هدف جلوگیری از تعطیلی دولت آمریکا تدوین شده رأی منفی داده  https://t.me/irna_1313/483278
- 2026-12-10T03:55:54Z @presstv: ‘Things could turn ugly’: US military chief warned of unwanted outcomes of war on Iran beforehand The head of US Central Command warned senior Trump administration officials less than two weeks before https://t.me/presstv/218207
- 2026-12-10T03:52:47Z @ynetalerts: 🔴 ‏התחזית: גשם בצפון ובמישור החוף, שלג בחרמון למבזק המלא ב-ynet > https://t.me/ynetalerts/79895
- 2026-12-10T03:52:29Z @bbcpersian: 🔻 حملات سایبری خدمات آنلاین دست کم ۱۷ ایالت آمریکا را مختل کرد دست‌کم ۱۷ ایالت آمریکا هدف موجی از حملات سایبری قرار گرفته‌اند که سامانه‌های بیمه بیکاری این ایالت‌ها را مختل کرده و توانایی کارگران برای https://t.me/bbcpersian/297158
- 2026-12-10T03:51:02Z @bbcpersian: 🔻 واکنش ترامپ به درخواست دموکرات‌های کنگره برای متوقف شدن جنگ با ایران در حالی که روز چهارشنبه مجلس نمایندگان آمریکا نخستین مصوبه خود برای جلوگیری از تعطیلی دولت را امضا و برای بررسی به سنا فرستاد، دو https://t.me/bbcpersian/297157
- 2026-12-10T03:50:46Z @indypersian: ♦️ به گزارش خبرگزاری مهر، نیروهای سازمان اطلاعات سپاه پاسداران پنج نفر را در شهرستان چالوس در استان مازندران به‌دلیل آنچه «شعارنویسی و توزیع پرچم شیر و خورشید» عنوان شده است، بازداشت کردند. این بازداش https://t.me/indypersian/184851
- 2026-12-10T03:48:42Z @akharinkhabar: 🔺 🔻 رگبار باران در برخی نواحی کشور سازمان هواشناسی: 🔹 امروز در مازندران، گلستان، ارتفاعات البرز شرقی، برخی مناطق خراسان، سیستان و بلوچستان، جنوب شرق کرمان، شرق هرمزگان همچنین بعدازظهر در شمال کردستان، https://t.me/akharinkhabar/649762
- 2026-12-10T03:47:46Z @bbcpersian: 🔻 نیویورک تایمز: برد کوپر ۱۳ روز قبل از حمله، سناریوهای احتمالی را برای ترامپ تشریح و هشدار داده بود روزنامه نیویورک تایمز در گزارشی نوشته:‌ «تنها ۱۳ روز پیش از آنکه دونالد ترامپ، رئیس‌جمهور آمریکا، ک https://t.me/bbcpersian/297156
- 2026-12-10T03:47:38Z @farsna: دستور کنست به نتانیاهو برای تخلیهٔ دفتر پارلمانی 🔹 پارلمان رژیم صهیونیستی به «بنیامین نتانیاهو» دستور داد که صبح پنجشنبه دفتر خود در ساختمان کنست را تخلیه کرده و تحویل دهد. @FarsNewsInt https://t.me/farsna/479193
- 2026-12-10T03:45:56Z @presstv: 🔸 The Bombing of the Kuhestak Wedding 🔸 "A pregnant woman died under the rubble" An eyewitness recounts the explosion that struck a residential area and the devastating aftermath of the US attack on a https://t.me/presstv/218206
- 2026-12-10T03:37:47Z @rnintel: 🇺🇸 🇮🇷 ⚡️ - President Trump says Democrats are demanding the return of U.S. troops engaged in the current war with Iran, but says he cannot bring them home because Iran can never be allowed to have a n https://t.me/rnintel/69619
- 2026-12-10T03:32:07Z @indypersian: ♦️ ویدیویی که روز چهارشنبه ۱۸ آذر در شبکه‌های اجتماعی منتشر شد، توزیع نفت سفید میان ساکنان بخش حصار گرمخان از توابع شهرستان بجنورد در استان خراسان شمالی را نشان می‌دهد. با کاهش دمای هوا و افزایش مصرف  https://t.me/indypersian/184850
- 2026-12-10T03:31:19Z @presstv: Fourteen US Navy sailors reportedly died by suicide while serving on deployments connected to the military campaign against Iran. @PressTV https://t.me/presstv/218205
- 2026-12-10T03:27:23Z @Middle_East_Spectator: 🇺🇸 🇮🇷 ⚡️ — President Trump via Truth Social: We’re in the process of winning the war with Iran and the Democrats are demanding that we bring home the troops, and quit. But we can’t do that because Ira https://t.me/Middle_East_Spectator/38572
- 2026-12-10T03:27:08Z @Middle_East_Spectator: 🇺🇸 🇮🇷 ⚡️ — President Trump via Truth Social: We’re in the process of winning the war with Iran and the Democrats are demanding that we bring home the troops, and quit. But we can’t do that because Ira https://t.me/Middle_East_Spectator/38571
- 2026-12-10T03:22:40Z @mehrnews: رگبار باران در برخی نواحی کشور سازمان هواشناسی: 🔺 امروز در مازندران، گلستان، ارتفاعات البرز شرقی، برخی مناطق خراسان، سیستان و بلوچستان، جنوب شرق کرمان، شرق هرمزگان همچنین بعدازظهر در شمال کردستان، آذر https://t.me/mehrnews/439591
- 2026-12-10T03:21:56Z @irna_1313: هشدار محرمانه فرمانده سنتکام به دولت ترامپ پیش از جنگ با ایران 🔹 نیویورک تایمز افشا کرد که برد کوپر فرمانده ستاد تروریستی فرماندهی مرکزی آمریکا (سنتکام) پیش از آغاز جنگ تجاوزکارانه این کشور علیه ایران https://t.me/irna_1313/483276
- 2026-12-10T03:21:43Z @iranintltv: آبلاردو د لا اسپریلا، رییس‌جمهوری کلمبیا، چهارشنبه ۱۸ آذر اعلام کرد هدف حمله‌ای پهپادی در استان نارینیو بوده که به کشته شدن یک زن و زخمی شدن یک نفر دیگر انجامیده است. به گزارش رویترز، د لا اسپریلا در  https://t.me/iranintltv/370844
- 2026-12-10T03:20:04Z @bbcpersian: 🔻 پلیس بریتانیا اعلام کرد که تحقیقات درباره چهار مردی را که در ماه سپتامبر در نزدیکی پایگاه هوایی فیرفورد بازداشت شده بودند، متوقف کرده و اقدام قضایی دیگری علیه آنها انجام نخواهد داد. دولت بریتانیا پی https://t.me/bbcpersian/297155
- 2026-12-10T03:18:45Z @indypersian: ♦️ به گزارش نیویورک تایمز، دریاسالار برد کوپر، فرمانده ستاد فرماندهی مرکزی ایالات متحده آمریکا (سنتکام)، ۱۳ روز پیش از آغاز جنگ با ایران، در پیامی محرمانه به مشاوران ارشد دونالد ترامپ هشدار داده بود ک https://t.me/indypersian/184849
- 2026-12-10T03:17:58Z @geopolitics_prime: 🔊 Netanyahu vows defiance as Knesset orders him to vacate office by morning 💬 "There is no one who has been written off more often in his lifetime than I have. We will stand, together we will fight, a https://t.me/geopolitics_prime/78950
- 2026-12-10T03:16:24Z @irna_1313: کابینه پیشنهادی آیزنکوت؛ «لیبرمن» وزیر جنگ و «گولان» وزیر امنیت داخلی رژیم اسرائیل می‌شوند 🔹 حزب «یشار» به ریاست «گادی آیزنکوت»، فهرست نهایی اعضای کابینه پیشنهادی خود را منتشر کرد که بر اساس آن، «آویگ https://t.me/irna_1313/483275
- 2026-12-10T03:07:28Z @iranintltv: رافائل گروسی، مدیرکل آژانس بین‌المللی انرژی اتمی، در گفت‌وگو با فاکس‌نیوز در واشینگتن گفت با وجود تلاش‌های دیپلماتیک برای دستیابی به توافق، بازرسان آژانس دسترسی لازم برای راستی‌آزمایی وضعیت مواد هسته‌ https://t.me/iranintltv/370843
- 2026-12-10T03:07:26Z @iranintltv: رافائل گروسی، مدیرکل آژانس بین‌المللی انرژی اتمی، در گفت‌وگو با فاکس‌نیوز در واشینگتن گفت با وجود تلاش‌های دیپلماتیک برای دستیابی به توافق، بازرسان آژانس دسترسی لازم برای راستی‌آزمایی وضعیت مواد هسته‌ https://t.me/iranintltv/370842
- 2026-12-10T03:07:01Z @presstv: FM Araghchi: US hegemony in region has ended ‘once and for all’ Foreign Minister Abbas Araghchi asserts that American hegemony in the region has come to an irreversible end, citing the US’s strategic  https://t.me/presstv/218203
- 2026-12-10T02:58:57Z @ynetalerts: 🔴 ‏נשיא קולומביה: הייתי יעד לניסיון התנקשות באמצעות כטב"ם, שני בני אדם נהרגו למבזק המלא ב-ynet > https://t.me/ynetalerts/79894
- 2026-12-10T02:58:50Z @akharinkhabar: 🔺️ 🔻 ادعای گروسی درخصوص اورانیوم با غنای بالای ایران دبیرکل آژانس بین‌المللی انرژی اتمی: 🔹️ اگرچه ایران می‌تواند از ۴۴۰ کیلوگرم اورانیوم با غنای بالای خود برای ساخت بمب اتمی استفاده کند، اما ما نمی‌گو https://t.me/akharinkhabar/649754
- 2026-12-10T02:52:20Z @indypersian: ⭕️ ۲۵ وزیر در دولت اسرائیل؛ شرکای ائتلافی آیزنکوت چگونه وزارتخانه‌ها را تقسیم می‌کنند؟ 📌 گادی آیزنکوت، نخست‌وزیر منتخب، وزارت کشور را نیز در اختیار خواهد داشت؛ آویگدور لیبرمن، وزیر دفاع و یائیر لاپید، https://t.me/indypersian/184848
- 2026-12-10T02:50:01Z @presstv: Wild mountain goats frolic through the snowy peaks of Iran's Alborz Mountains. @PressTV https://t.me/presstv/218201
- 2026-12-10T02:45:33Z @iranintltv: به گفته فاطمه مهاجرانی، سخنگوی دولت جمهوری اسلامی، سراسر کشور چهارشنبه ۱۸ آذر به‌دلیل شیوع آنفلوآنزا و صرفه‌جویی در مصرف سوخت تعطیل شد و مدارس و دانشگاه‌ها غیرحضوری شدند؛ سه روز پس از آنکه علیرضا کاظم https://t.me/iranintltv/370839
- 2026-12-10T02:42:58Z @geopolitics_prime: 🔍 US begs shipowners to risk their lives in the Strait of Hormuz — report US officials held a closed-door meeting in London with over 100 shipowners and traders, pleading with them to take on more ris https://t.me/geopolitics_prime/78949
- 2026-12-10T02:40:05Z @presstv: Bloomberg reported that a US defense bill provision introduced by Rep. Sara Jacobs would require the Pentagon to publicly release an unclassified report on the Minab school strike, with 75% of Hegseth https://t.me/presstv/218200
- 2026-12-10T02:35:38Z @mehrnews: گروسی: از محل ذخایر اورانیوم غنی‌شده ایران اطلاعی نداریم/ نمی‌گوییم ایران در حال ساخت سلاح هسته‌ای است مدیرکل آژانس اتمی در مصاحبه با شبکه «فاکس نیوز» ادعا کرد: 🔺 اگرچه ایران می‌تواند از ۴۴۰ کیلوگرم ا https://t.me/mehrnews/439590
- 2026-12-10T02:26:49Z @euronewspe: مارکو روبیو، وزیر خارجه آمریکا، روز چهارشنبه در نشست مطبوعاتی با انبوهی از پرسش‌ها درباره جنگ با ایران روبرو شد. او تاکید کرد که سیاست آمریکا در قبال برنامه هسته‌ای ایران همواره «غنی‌سازی صفر» بوده اس https://t.me/euronewspe/93181
- 2026-12-10T02:20:11Z @bbcpersian: 🔻 مارکو روبیو، وزیر خارجه آمریکا، پس از آنکه ولودیمیر زلنسکی، رئیس جمهور اوکراین، اظهار داشت که دولت ترامپ نمی‌خواهد اوکراین در جنگ علیه روسیه پیروز شود، او را به «ناسپاسی» متهم کرد. آقای روبیو در سخن https://t.me/bbcpersian/297154
- 2026-12-10T02:17:23Z @irna_1313: کنست از نتانیاهو خواست دفتر خود را ترک کند 🔹 بر اساس گزارش‌های منتشر شده،‌ پارلمان اسرائیل (کنست) به نخست وزیر رژیم صهیونیستی اطلاع داده است که باید دفتر مورد استفاده خود در ساختمان پارلمان در سرزمین  https://t.me/irna_1313/483267
- 2026-12-10T02:15:59Z @indypersian: ⭕️ توافق ائتلافی آیزنکوت: به جلوگیری از هسته‌ای‌شدن ایران و حذف تهدید‌های راهبردی رژیم متعهدیم 📌 دولت برای از میان برداشتن تهدیدهای راهبردی ناشی از رژیم ایران و نیروهای نیابتی آن، از جمله حزب‌الله در  https://t.me/indypersian/184847
- 2026-12-10T02:15:38Z @isna94: بلومبرگ: در لایحه بودجه دفاعی آمریکا، بندی برای الزام پنتاگون به انتشار نسخه غیرمحرمانه گزارش تحقیقات حمله به مدرسه شجره طیبه میناب و اسناد پشتیبان آن گنجانده شده است 🔹 این پیشنهاد را سارا جیکوبز، نما https://t.me/isna94/417651
- 2026-12-10T02:12:35Z @iranintltv: تروی مینک، وزیر نیروی هوایی آمریکا، چهارشنبه ۱۸ آذر گفت ایالات متحده در صورت تامین بودجه کافی می‌تواند در سال ۲۰۲۷ یک رهگیر موشکی مستقر در فضا را در چارچوب برنامه دفاعی «گنبد طلایی» آزمایش کند. به گزا https://t.me/iranintltv/370838
- 2026-12-10T02:06:21Z @irna_1313: نمایش شکوه هفت هزار ساله ایران در سرزمین سامورایی‌ها 🔹 فیلم مستند «هفت رخ فرخ ایران» با حضور فرهیختگان ژاپنی علاقه مند به فرهنگ و تمدن ایران در محل سالن فردوسی سفارت جمهوری اسلامی ایران در توکیو به نم https://t.me/irna_1313/483266
- 2026-12-10T02:05:19Z @akharinkhabar: 🎥 ترامپ: به همه حاضران در این جمع قول می‌دهم که پس از پایان دوره ریاست‌جمهوری‌ام، به اسرائیل بروم و برای نخست‌وزیر شدن اقدام کنم! @Akharinkhabar | akharinkhabar.ir https://t.me/akharinkhabar/649753
- 2026-12-10T02:03:04Z @irna_1313: 🕌 اوقات شرعی | اذان صبح به افق تهران امام جواد (ع) می‌فرماید: لا یَضُرُّكَ سَخَطُ مَنْ رِضاهُ الْجَوْرُ. كسی كه طالب رضایت خداوند متعال باشد، دشمنی ستمگران، او را زیان و ضرر نمی‌رساند. @IRNA_1313 https://t.me/irna_1313/483265
- 2026-12-10T02:01:32Z @akharinkhabar: 🎥 خیال‌پردازی ترامپ: ایرانی‌ها هیچ نیروی نظامی ندارند؛ کشتی‌های آن‌ها غرق شده‌اند @Akharinkhabar | akharinkhabar.ir https://t.me/akharinkhabar/649752
- 2026-12-10T02:01:05Z @presstv: The New York Times has revealed that CENTCOM Commander Adm. Brad Cooper warned the Trump administration 13 days before the war with Iran began that inadequate postwar planning could leave the US in a  https://t.me/presstv/218195
- 2026-12-10T01:58:02Z @irna_1313: اعتراف ارتش رژیم اسرائیل به شهادت جوان بازداشت‌شده فلسطینی به دست یک صهیونیست مسلح 🔹 ارتش رژیم صهیونیستی در بیانیه‌ای اذعان کرد که یک جوان ۳۳ ساله اهل شهرک بیت‌امر در شمال الخلیل بر اثر تیراندازی یک ش https://t.me/irna_1313/483264
- 2026-12-10T01:56:25Z @akharinkhabar: 🔺️ 🔻 افشای هشدار محرمانه فرمانده سنتکام به دولت ترامپ پیش از جنگ با ایران: هیچ برنامه‌ای برای تحقق اهدافمان وجود ندارد نیویورک‌تایمز فاش کرد: 🔹️ دریاسالار برد کوپر، فرمانده سنتکام، ۱۳ روز پیش از آغاز  https://t.me/akharinkhabar/649750
- 2026-12-10T01:55:51Z @isna94: درخواست کنست از نتانیاهو برای تخلیه دفتر نخست‌وزیری 🔹 میخائیل شِمِش، خبرنگار کانال ۱۳ اسرائیل، اطلاع داد که مقامات پارلمان اسرائیل به بنیامین نتانیاهو، نخست‌وزیر سابق این رژیم، اطلاع دادند که باید امر https://t.me/isna94/417650
- 2026-12-10T01:53:35Z @isna94: افشای هشدار محرمانه فرمانده سنتکام به دولت ترامپ پیش از جنگ با ایران/ هیچ برنامه‌ای برای تحقق اهدافمان وجود ندارد نیویورک‌تایمز فاش کرد: 🔹 دریاسالار برد کوپر، فرمانده سنتکام، ۱۳ روز پیش از آغاز جنگ با https://t.me/isna94/417649
