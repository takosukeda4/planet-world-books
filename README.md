# planet-world-books

Text and page images for the library of the VRChat world "Just Planetarium" (Just プラネタリウム). The world fetches these files at run time and shows them as books.
VRChat のワールド「Just プラネタリウム」の書庫で読む、世界の本の本文とページ画像を置いています。

## Layout
- `v1/en/index.txt`, `v1/en/p/0000.txt` ... `0608.txt`: book index and paged text of 120 English-language books and 33 books in the original language (German, French, Italian, Spanish, Latin, Russian).
- `v1/<id>/0001.jpg` ..., `thumb.jpg`, `book.json`: books shown as page images (ids 820001-820007; Hebrew, Greek, Arabic and Ancient Greek texts). Each JPEG is a two-page spread (2048 px wide) typeset from the text; `book.json` holds the title, source and license of the book.

## Licenses in short
- Texts marked "public domain" below are in the public domain.
- Texts from Wikisource are licensed CC BY-SA 4.0. In the book only the source name is shown ("Text: Wikisource (fr.wikisource.org)"); the license is listed here.
- The Quran text is from Tanzil Project (https://tanzil.net), CC BY 3.0, unchanged.
- The page images of the books taken from the Perseus Digital Library (CC BY-SA 4.0) are an adaptation (typeset pages) and are shared under the same license, CC BY-SA 4.0.
- CC BY-SA 4.0: https://creativecommons.org/licenses/by-sa/4.0/ ; CC BY 3.0: https://creativecommons.org/licenses/by/3.0/ ; CC0 1.0: https://creativecommons.org/publicdomain/zero/1.0/

## Page-image books (v1/820001-820007)
| id | Book | Source | License |
|---|---|---|---|
| 820001 | The Hebrew Bible (Westminster Leningrad Codex) (Hebrew) | Westminster Leningrad Codex (WLC). Word forms taken from the Open Scriptures Hebrew Bible (github.com/openscriptures/morphhb, wlc/*.xml); morphology tags not used. | Public domain (WLC text). OSHB: "The text of the WLC remains in the Public Domain". |
| 820002 | The Greek New Testament (Nestle 1904) (コイネー・Greek) | Nestle 1904 Greek New Testament (British and Foreign Bible Society, 1904). Transcription by Diego Renato dos Santos (declared public domain); word list from biblicalhumanities.org Nestle1904 morph/Nestle1904.csv (CC0). | Public domain (1904 text; transcription declared public domain; CSV CC0 1.0) |
| 820003 | The Quran (Tanzil Uthmani text) (Arabic) | Tanzil Quran Text (Uthmani, Version 1.1), Tanzil Project, https://tanzil.net | Creative Commons Attribution 3.0 (Tanzil Project). Verbatim; the text is not changed. |
| 820004 | Apology of Socrates (Ancient Greek) | Perseus Digital Library, canonical-greekLit: data/tlg0059.tlg002.perseus-grc2.xml (John Burnet (ed.), Platonis Opera, vol. 1, Oxford: Clarendon Press, 1905) | CC BY-SA 4.0 (text: Perseus Digital Library; page images: same license) |
| 820005 | Symposium (Ancient Greek) | Perseus Digital Library, canonical-greekLit: data/tlg0059.tlg011.perseus-grc2.xml (John Burnet (ed.), Platonis Opera, vol. 2, Oxford: Clarendon Press, 1910) | CC BY-SA 4.0 (text: Perseus Digital Library; page images: same license) |
| 820006 | Meditations (Ta eis heauton) (Ancient Greek) | Perseus Digital Library, canonical-greekLit: data/tlg0562.tlg001.perseus-grc2.xml (J. H. Leopold (ed.), M. Antoninus Imperator Ad Se Ipsum, Leipzig: Teubner, 1908) | CC BY-SA 4.0 (text: Perseus Digital Library; page images: same license) |
| 820007 | Iliad (Ancient Greek) | Perseus Digital Library, canonical-greekLit: data/tlg0012.tlg001.perseus-grc2.xml (D. B. Monro and T. W. Allen (eds.), Homeri Opera, 3rd ed., Oxford: Clarendon Press, 1920) | CC BY-SA 4.0 (text: Perseus Digital Library; page images: same license) |

Notes on these books:
- 820001 Hebrew Bible: Westminster Leningrad Codex via Open Scriptures Hebrew Bible (https://github.com/openscriptures/morphhb). Only word spellings and vowel points are used; accents, meteg, paseq, ketiv/qere notes and morphology tags are removed.
- 820002 Greek New Testament: Nestle 1904, transcription by Diego Renato dos Santos (declared public domain); word list from biblicalhumanities.org Nestle1904 (CC0 1.0).
- 820003 Quran: the full Tanzil notice is reproduced below as required by its terms of use.
- 820004-820007: Greek text from the Perseus Digital Library, canonical-greekLit (https://github.com/PerseusDL/canonical-greekLit), CC BY-SA 4.0. Notes and critical marks removed.
- Fonts used to typeset the pages (all SIL Open Font License 1.1): Ezra SIL (Hebrew, https://software.sil.org), EB Garamond (Greek, https://github.com/google/fonts), Amiri Quran (Arabic, https://github.com/google/fonts). The few Japanese lines (titles) use Yu Mincho from Windows.

### Quran text notice (Tanzil)
```

# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  Tanzil Quran Text (Uthmani, Version 1.1)
#  Copyright (C) 2007-2026 Tanzil Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at Tanzil Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (Tanzil Project) is clearly indicated, 
#    and a link is made to tanzil.net to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: http://tanzil.net/updates/
#
#====================================================================
```

## Original-language books (v1/en, ids 810001-810037)
Text only. Source column: "public domain" means the text is in the public domain.
| id | Title | Author | Language | Text source and license |
|---|---|---|---|---|
| 810001 | Also sprach Zarathustra | Friedrich Nietzsche | German | public domain |
| 810002 | Jenseits von Gut und Böse | Friedrich Nietzsche | German | public domain |
| 810003 | Die Geburt der Tragödie | Friedrich Nietzsche | German | public domain |
| 810004 | Ecce homo | Friedrich Nietzsche | German | public domain |
| 810005 | Götzen-Dämmerung | Friedrich Nietzsche | German | public domain |
| 810006 | Menschliches, Allzumenschliches | Friedrich Nietzsche | German | public domain |
| 810007 | Der Wille zur Macht | Friedrich Nietzsche | German | public domain |
| 810011 | Faust. Der Tragödie erster Teil | Johann Wolfgang von Goethe | German | public domain |
| 810012 | Faust. Der Tragödie zweiter Teil | Johann Wolfgang von Goethe | German | public domain |
| 810013 | Die Wahlverwandtschaften | Johann Wolfgang von Goethe | German | public domain |
| 810014 | Iphigenie auf Tauris | Johann Wolfgang von Goethe | German | public domain |
| 810015 | West-östlicher Divan | Johann Wolfgang von Goethe | German | public domain |
| 810016 | Kritik der reinen Vernunft | Immanuel Kant | German | public domain |
| 810017 | Kritik der praktischen Vernunft | Immanuel Kant | German | public domain |
| 810018 | Zum ewigen Frieden | Immanuel Kant | German | public domain |
| 810019 | Aphorismen zur Lebensweisheit | Arthur Schopenhauer | German | public domain |
| 810021 | Phänomenologie des Geistes | Georg Wilhelm Friedrich Hegel | German | public domain |
| 810022 | Kabale und Liebe | Friedrich Schiller | German | public domain |
| 810023 | Buch der Lieder | Heinrich Heine | German | public domain |
| 810024 | Les Misérables. Tome I: Fantine | Victor Hugo | French | public domain |
| 810025 | Notre-Dame de Paris | Victor Hugo | French | public domain |
| 810026 | Essais (Livre premier) | Michel de Montaigne | French | public domain |
| 810027 | Les Fleurs du Mal | Charles Baudelaire | French | public domain |
| 810028 | Pensées | Blaise Pascal | French | Wikisource, CC BY-SA 4.0. Page: https://fr.wikisource.org/wiki/Pens%C3%A9es_(Pascal,_%C3%A9d._Brunschvicg) (fr.wikisource: Pensées (Pascal, éd. Brunschvicg)). License: https://creativecommons.org/licenses/by-sa/4.0/ |
| 810029 | Discours de la méthode | René Descartes | French | public domain |
| 810030 | La Divina Commedia | Dante Alighieri | Italian | public domain |
| 810031 | El ingenioso hidalgo don Quijote de la Mancha | Miguel de Cervantes | Spanish | public domain |
| 810032 | Aeneis | Publius Vergilius Maro | Latin | public domain |
| 810033 | Georgica | Publius Vergilius Maro | Latin | public domain |
| 810034 | Biblia Sacra Vulgata (Clementina) | Hieronymus | Latin | Clementine Vulgate 1598 from eBible.org (https://ebible.org/), public domain (marked Public Domain by eBible.org); the Glossa Ordinaria commentary is not included |
| 810035 | Преступление и наказание | Fyodor Dostoevsky | Russian | Wikisource, CC BY-SA 4.0. Page: https://ru.wikisource.org/wiki/%D0%9F%D1%80%D0%B5%D1%81%D1%82%D1%83%D0%BF%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5_%D0%B8_%D0%BD%D0%B0%D0%BA%D0%B0%D0%B7%D0%B0%D0%BD%D0%B8%D0%B5_(%D0%94%D0%BE%D1%81%D1%82%D0%BE%D0%B5%D0%B2%D1%81%D0%BA%D0%B8%D0%B9) (ru.wikisource: Преступление и наказание (Достоевский)). License: https://creativecommons.org/licenses/by-sa/4.0/ |
| 810036 | Война и мир | Lev Tolstoy | Russian | Wikisource, CC BY-SA 4.0. Page: https://ru.wikisource.org/wiki/%D0%92%D0%BE%D0%B9%D0%BD%D0%B0_%D0%B8_%D0%BC%D0%B8%D1%80_(%D0%A2%D0%BE%D0%BB%D1%81%D1%82%D0%BE%D0%B9) (ru.wikisource: Война и мир (Толстой)). License: https://creativecommons.org/licenses/by-sa/4.0/ |
| 810037 | Вишнёвый сад | Anton Chekhov | Russian | Wikisource, CC BY-SA 4.0. Page: https://ru.wikisource.org/wiki/%D0%92%D0%B8%D1%88%D0%BD%D1%91%D0%B2%D1%8B%D0%B9_%D1%81%D0%B0%D0%B4_(%D0%A7%D0%B5%D1%85%D0%BE%D0%B2) (ru.wikisource: Вишнёвый сад (Чехов)). License: https://creativecommons.org/licenses/by-sa/4.0/ |

## English-language books (v1/en, ids 800001-800120)
Text from Standard Ebooks (https://standardebooks.org), public domain. Each title links to its Standard Ebooks page.
| id | Title | Author | Source |
|---|---|---|---|
| 800001 | Alice's Adventures in Wonderland | Lewis Carroll | https://standardebooks.org/ebooks/lewis-carroll/alices-adventures-in-wonderland/john-tenniel |
| 800002 | Short Fiction | Joseph Conrad | https://standardebooks.org/ebooks/joseph-conrad/short-fiction |
| 800003 | Great Expectations | Charles Dickens | https://standardebooks.org/ebooks/charles-dickens/great-expectations |
| 800004 | Madame Bovary | Gustave Flaubert | https://standardebooks.org/ebooks/gustave-flaubert/madame-bovary/eleanor-marx-aveling |
| 800005 | Cranford | Elizabeth Gaskell | https://standardebooks.org/ebooks/elizabeth-gaskell/cranford |
| 800006 | Short Fiction | O. Henry | https://standardebooks.org/ebooks/o-henry/short-fiction |
| 800007 | Ulysses | James Joyce | https://standardebooks.org/ebooks/james-joyce/ulysses |
| 800008 | The Life and Opinions of Tristram Shandy, Gentleman | Laurence Sterne | https://standardebooks.org/ebooks/laurence-sterne/the-life-and-opinions-of-tristram-shandy-gentleman |
| 800009 | Barchester Towers | Anthony Trollope | https://standardebooks.org/ebooks/anthony-trollope/barchester-towers |
| 800010 | The Adventures of Tom Sawyer | Mark Twain | https://standardebooks.org/ebooks/mark-twain/the-adventures-of-tom-sawyer |
| 800011 | Ethan Frome | Edith Wharton | https://standardebooks.org/ebooks/edith-wharton/ethan-frome |
| 800012 | Mrs. Dalloway | Virginia Woolf | https://standardebooks.org/ebooks/virginia-woolf/mrs-dalloway |
| 800013 | Sense and Sensibility | Jane Austen | https://standardebooks.org/ebooks/jane-austen/sense-and-sensibility |
| 800014 | Pride and Prejudice | Jane Austen | https://standardebooks.org/ebooks/jane-austen/pride-and-prejudice |
| 800015 | Persuasion | Jane Austen | https://standardebooks.org/ebooks/jane-austen/persuasion |
| 800016 | Jane Eyre | Charlotte Brontë | https://standardebooks.org/ebooks/charlotte-bronte/jane-eyre |
| 800017 | The Mill on the Floss | George Eliot | https://standardebooks.org/ebooks/george-eliot/the-mill-on-the-floss |
| 800018 | The Great Gatsby | F. Scott Fitzgerald | https://standardebooks.org/ebooks/f-scott-fitzgerald/the-great-gatsby |
| 800019 | The Return of the Native | Thomas Hardy | https://standardebooks.org/ebooks/thomas-hardy/the-return-of-the-native |
| 800020 | The Age of Innocence | Edith Wharton | https://standardebooks.org/ebooks/edith-wharton/the-age-of-innocence |
| 800021 | The Red Badge of Courage | Stephen Crane | https://standardebooks.org/ebooks/stephen-crane/the-red-badge-of-courage |
| 800022 | A Tale of Two Cities | Charles Dickens | https://standardebooks.org/ebooks/charles-dickens/a-tale-of-two-cities |
| 800023 | Middlemarch | George Eliot | https://standardebooks.org/ebooks/george-eliot/middlemarch |
| 800024 | Notre-Dame de Paris | Victor Hugo | https://standardebooks.org/ebooks/victor-hugo/notre-dame-de-paris/isabel-f-hapgood |
| 800025 | The Last of the Mohicans | James Fenimore Cooper | https://standardebooks.org/ebooks/james-fenimore-cooper/the-last-of-the-mohicans |
| 800026 | The Life and Adventures of Robinson Crusoe | Daniel Defoe | https://standardebooks.org/ebooks/daniel-defoe/the-life-and-adventures-of-robinson-crusoe |
| 800027 | The Jungle Book | Rudyard Kipling | https://standardebooks.org/ebooks/rudyard-kipling/the-jungle-book |
| 800028 | The Call of the Wild | Jack London | https://standardebooks.org/ebooks/jack-london/the-call-of-the-wild |
| 800029 | White Fang | Jack London | https://standardebooks.org/ebooks/jack-london/white-fang |
| 800030 | Journals | Alexander Mackenzie | https://standardebooks.org/ebooks/alexander-mackenzie/journals |
| 800031 | Typee | Herman Melville | https://standardebooks.org/ebooks/herman-melville/typee |
| 800032 | Moby Dick | Herman Melville | https://standardebooks.org/ebooks/herman-melville/moby-dick |
| 800033 | The Railway Children | E. Nesbit | https://standardebooks.org/ebooks/e-nesbit/the-railway-children |
| 800034 | Treasure Island | Robert Louis Stevenson | https://standardebooks.org/ebooks/robert-louis-stevenson/treasure-island |
| 800035 | The Adventures of Huckleberry Finn | Mark Twain | https://standardebooks.org/ebooks/mark-twain/the-adventures-of-huckleberry-finn |
| 800036 | Lady Audley’s Secret | M. E. Braddon | https://standardebooks.org/ebooks/m-e-braddon/lady-audleys-secret |
| 800037 | The Trail of the Serpent | M. E. Braddon | https://standardebooks.org/ebooks/m-e-braddon/the-trail-of-the-serpent |
| 800038 | The Thirty-Nine Steps | John Buchan | https://standardebooks.org/ebooks/john-buchan/the-thirty-nine-steps |
| 800039 | The Adventures of Sherlock Holmes | Arthur Conan Doyle | https://standardebooks.org/ebooks/arthur-conan-doyle/the-adventures-of-sherlock-holmes |
| 800040 | The Hound of the Baskervilles | Arthur Conan Doyle | https://standardebooks.org/ebooks/arthur-conan-doyle/the-hound-of-the-baskervilles |
| 800041 | The Dead Letter | Metta Victor | https://standardebooks.org/ebooks/metta-victor/the-dead-letter |
| 800042 | The Crimson Circle | Edgar Wallace | https://standardebooks.org/ebooks/edgar-wallace/the-crimson-circle |
| 800043 | Terror Keep | Edgar Wallace | https://standardebooks.org/ebooks/edgar-wallace/terror-keep |
| 800044 | Wuthering Heights | Emily Brontë | https://standardebooks.org/ebooks/emily-bronte/wuthering-heights |
| 800045 | The Turn of the Screw | Henry James | https://standardebooks.org/ebooks/henry-james/the-turn-of-the-screw |
| 800046 | The Beetle | Richard Marsh | https://standardebooks.org/ebooks/richard-marsh/the-beetle |
| 800047 | Melmoth the Wanderer | Charles Robert Maturin | https://standardebooks.org/ebooks/charles-robert-maturin/melmoth-the-wanderer |
| 800048 | Short Fiction | Edgar Allan Poe | https://standardebooks.org/ebooks/edgar-allan-poe/short-fiction |
| 800049 | Dracula | Bram Stoker | https://standardebooks.org/ebooks/bram-stoker/dracula |
| 800050 | The Castle of Otranto | Horace Walpole | https://standardebooks.org/ebooks/horace-walpole/the-castle-of-otranto |
| 800051 | Peter and Wendy | J. M. Barrie | https://standardebooks.org/ebooks/j-m-barrie/peter-and-wendy |
| 800052 | The Wonderful Wizard of Oz | L. Frank Baum | https://standardebooks.org/ebooks/l-frank-baum/the-wonderful-wizard-of-oz |
| 800053 | A Princess of Mars | Edgar Rice Burroughs | https://standardebooks.org/ebooks/edgar-rice-burroughs/a-princess-of-mars |
| 800054 | The Gods of Mars | Edgar Rice Burroughs | https://standardebooks.org/ebooks/edgar-rice-burroughs/the-gods-of-mars |
| 800055 | The King in Yellow | Robert W. Chambers | https://standardebooks.org/ebooks/robert-w-chambers/the-king-in-yellow |
| 800056 | Zuni Folktales | Frank Hamilton Cushing | https://standardebooks.org/ebooks/frank-hamilton-cushing/zuni-folktales |
| 800057 | Herland | Charlotte Perkins Gilman | https://standardebooks.org/ebooks/charlotte-perkins-gilman/herland |
| 800058 | The Wind in the Willows | Kenneth Grahame | https://standardebooks.org/ebooks/kenneth-grahame/the-wind-in-the-willows |
| 800059 | Allan Quatermain | H. Rider Haggard | https://standardebooks.org/ebooks/h-rider-haggard/allan-quatermain |
| 800060 | The Windfairies | Mary De Morgan | https://standardebooks.org/ebooks/mary-de-morgan/the-windfairies |
| 800061 | Frankenstein | Mary Shelley | https://standardebooks.org/ebooks/mary-shelley/frankenstein |
| 800062 | The Strange Case of Dr. Jekyll and Mr. Hyde | Robert Louis Stevenson | https://standardebooks.org/ebooks/robert-louis-stevenson/the-strange-case-of-dr-jekyll-and-mr-hyde |
| 800063 | Gulliver’s Travels | Jonathan Swift | https://standardebooks.org/ebooks/jonathan-swift/gullivers-travels |
| 800064 | The Time Machine | H. G. Wells | https://standardebooks.org/ebooks/h-g-wells/the-time-machine |
| 800065 | The War of the Worlds | H. G. Wells | https://standardebooks.org/ebooks/h-g-wells/the-war-of-the-worlds |
| 800066 | The Secret Garden | Frances Hodgson Burnett | https://standardebooks.org/ebooks/frances-hodgson-burnett/the-secret-garden |
| 800067 | Through the Looking-Glass | Lewis Carroll | https://standardebooks.org/ebooks/lewis-carroll/through-the-looking-glass/john-tenniel |
| 800068 | North and South | Elizabeth Gaskell | https://standardebooks.org/ebooks/elizabeth-gaskell/north-and-south |
| 800069 | Tess of the d’Urbervilles | Thomas Hardy | https://standardebooks.org/ebooks/thomas-hardy/tess-of-the-durbervilles |
| 800070 | The Scarlet Letter | Nathaniel Hawthorne | https://standardebooks.org/ebooks/nathaniel-hawthorne/the-scarlet-letter |
| 800071 | Indian Fairy Tales | Joseph Jacobs | https://standardebooks.org/ebooks/joseph-jacobs/indian-fairy-tales |
| 800072 | Just So Stories | Rudyard Kipling | https://standardebooks.org/ebooks/rudyard-kipling/just-so-stories |
| 800073 | Anne of Green Gables | L. M. Montgomery | https://standardebooks.org/ebooks/l-m-montgomery/anne-of-green-gables |
| 800074 | Black Beauty | Anna Sewell | https://standardebooks.org/ebooks/anna-sewell/black-beauty |
| 800075 | The Devil’s Dictionary | Ambrose Bierce | https://standardebooks.org/ebooks/ambrose-bierce/the-devils-dictionary |
| 800076 | Evelina | Fanny Burney | https://standardebooks.org/ebooks/fanny-burney/evelina |
| 800077 | Captain Jinks, Hero | Ernest Howard Crosby | https://standardebooks.org/ebooks/ernest-howard-crosby/captain-jinks-hero |
| 800078 | Main Street | Sinclair Lewis | https://standardebooks.org/ebooks/sinclair-lewis/main-street |
| 800079 | The Experiences of Loveday Brooke, Lady Detective | Catherine Louisa Pirkis | https://standardebooks.org/ebooks/catherine-louisa-pirkis/the-experiences-of-loveday-brooke-lady-detective |
| 800080 | The Divine Comedy | Dante Alighieri | https://standardebooks.org/ebooks/dante-alighieri/the-divine-comedy/henry-wadsworth-longfellow |
| 800081 | Festus | Philip James Bailey | https://standardebooks.org/ebooks/philip-james-bailey/festus |
| 800082 | Don Juan | Lord Byron | https://standardebooks.org/ebooks/lord-byron/don-juan |
| 800083 | The Canterbury Tales | Geoffrey Chaucer | https://standardebooks.org/ebooks/geoffrey-chaucer/the-canterbury-tales |
| 800084 | Poetry | George MacDonald | https://standardebooks.org/ebooks/george-macdonald/poetry |
| 800085 | Paradise Lost | John Milton | https://standardebooks.org/ebooks/john-milton/paradise-lost |
| 800086 | Leaves of Grass | Walt Whitman | https://standardebooks.org/ebooks/walt-whitman/leaves-of-grass |
| 800087 | The Seagull | Anton Chekhov | https://standardebooks.org/ebooks/anton-chekhov/the-seagull/constance-garnett |
| 800088 | Edward II | Christopher Marlowe | https://standardebooks.org/ebooks/christopher-marlowe/edward-ii |
| 800089 | Love’s Labour’s Lost | William Shakespeare | https://standardebooks.org/ebooks/william-shakespeare/loves-labours-lost |
| 800090 | A Midsummer Night’s Dream | William Shakespeare | https://standardebooks.org/ebooks/william-shakespeare/a-midsummer-nights-dream |
| 800091 | Pygmalion | George Bernard Shaw | https://standardebooks.org/ebooks/george-bernard-shaw/pygmalion |
| 800092 | The Duchess of Malfi | John Webster | https://standardebooks.org/ebooks/john-webster/the-duchess-of-malfi |
| 800093 | The Importance of Being Earnest | Oscar Wilde | https://standardebooks.org/ebooks/oscar-wilde/the-importance-of-being-earnest |
| 800094 | Little Women | Louisa May Alcott | https://standardebooks.org/ebooks/louisa-may-alcott/little-women |
| 800095 | Struggles and Triumphs | P. T. Barnum | https://standardebooks.org/ebooks/p-t-barnum/struggles-and-triumphs |
| 800096 | The Autobiography of Benjamin Franklin | Benjamin Franklin | https://standardebooks.org/ebooks/benjamin-franklin/the-autobiography-of-benjamin-franklin |
| 800097 | A Portrait of the Artist as a Young Man | James Joyce | https://standardebooks.org/ebooks/james-joyce/a-portrait-of-the-artist-as-a-young-man |
| 800098 | The Diary | Samuel Pepys | https://standardebooks.org/ebooks/samuel-pepys/the-diary |
| 800099 | Up from Slavery | Booker T. Washington | https://standardebooks.org/ebooks/booker-t-washington/up-from-slavery |
| 800100 | Night and Day | Virginia Woolf | https://standardebooks.org/ebooks/virginia-woolf/night-and-day |
| 800101 | The Four Men | Hilaire Belloc | https://standardebooks.org/ebooks/hilaire-belloc/the-four-men |
| 800102 | Three Men in a Boat | Jerome K. Jerome | https://standardebooks.org/ebooks/jerome-k-jerome/three-men-in-a-boat |
| 800103 | Two Years Before the Mast | Richard Henry Dana Jr. | https://standardebooks.org/ebooks/richard-henry-dana-jr/two-years-before-the-mast |
| 800104 | Through the Brazilian Wilderness | Theodore Roosevelt | https://standardebooks.org/ebooks/theodore-roosevelt/through-the-brazilian-wilderness |
| 800105 | The Night Land | William Hope Hodgson | https://standardebooks.org/ebooks/william-hope-hodgson/the-night-land |
| 800106 | The Mummy! | Jane C. Loudon | https://standardebooks.org/ebooks/jane-c-loudon/the-mummy |
| 800107 | The Last Man | Mary Shelley | https://standardebooks.org/ebooks/mary-shelley/the-last-man |
| 800108 | Democracy and Education | John Dewey | https://standardebooks.org/ebooks/john-dewey/democracy-and-education |
| 800109 | A Treatise of Human Nature | David Hume | https://standardebooks.org/ebooks/david-hume/a-treatise-of-human-nature |
| 800110 | An Enquiry Concerning Human Understanding | David Hume | https://standardebooks.org/ebooks/david-hume/an-enquiry-concerning-human-understanding |
| 800111 | On Liberty | John Stuart Mill | https://standardebooks.org/ebooks/john-stuart-mill/on-liberty |
| 800112 | A Pluralistic Universe | William James | https://standardebooks.org/ebooks/william-james/a-pluralistic-universe |
| 800113 | Leviathan | Thomas Hobbes | https://standardebooks.org/ebooks/thomas-hobbes/leviathan |
| 800114 | The Picture of Dorian Gray | Oscar Wilde | https://standardebooks.org/ebooks/oscar-wilde/the-picture-of-dorian-gray |
| 800115 | A Vindication of the Rights of Woman | Mary Wollstonecraft | https://standardebooks.org/ebooks/mary-wollstonecraft/a-vindication-of-the-rights-of-woman |
| 800116 | The Federalist Papers | Alexander Hamilton | https://standardebooks.org/ebooks/alexander-hamilton_john-jay_james-madison/the-federalist-papers |
| 800117 | How the Other Half Lives | Jacob Riis | https://standardebooks.org/ebooks/jacob-riis/how-the-other-half-lives |
| 800118 | Uncle Tom’s Cabin | Harriet Beecher Stowe | https://standardebooks.org/ebooks/harriet-beecher-stowe/uncle-toms-cabin |
| 800119 | In the Midst of Life | Ambrose Bierce | https://standardebooks.org/ebooks/ambrose-bierce/in-the-midst-of-life |
| 800120 | While the Billy Boils | Henry Lawson | https://standardebooks.org/ebooks/henry-lawson/while-the-billy-boils |

## Not stated
Licenses that are not written in the source files are not guessed here. The license of the formatting work by Standard Ebooks itself is not recorded in this repository (the underlying texts are public domain).

## 本ごとのライセンス（2026-12-04。本の中の奥付には出所の名前だけを書き、ライセンスの表記はここに置きます）
- 洋書 120 冊（id 800001〜、pack 0000〜0464）: 本文は Standard Ebooks さん（standardebooks.org）の版。Standard Ebooks さんは本文と編集を CC0 1.0 で公開しています（https://creativecommons.org/publicdomain/zero/1.0/）。
- 原書（id 810001〜810037、pack 0465〜0608）:
  - Project Gutenberg さんの本 28 冊: 原典は著作権の保護期間が満了した本（パブリックドメイン）。Project Gutenberg さんの商標の規約に従い、名前・規約・頭と尾の文は外してあります（奥付は「Text: digitized public edition」）。
  - ウルガタ（810037 ほか）: eBible.org さんの Clementine Vulgate 1598。パブリックドメイン（eBible.org さんの copr.htm の記載）。
  - パスカル『パンセ』（fr.wikisource.org、Brunschvicg 版）・ロシア語 3 冊（ru.wikisource.org）: ウィキソースさんの本文は CC BY-SA 4.0（https://creativecommons.org/licenses/by-sa/4.0/）。表示の求め: 作品名・ウィキソースさんの出典ページ・ライセンスとその URL を示し、改変したこと（ウィキの記号・注を外し、ページに分けた）を示します。この pack も CC BY-SA 4.0 で共有します。
- 字の扱い: 2026-12-04 から、字体に無い字を ? にせず元の字のまま入れています（ギリシャ文字など）。
