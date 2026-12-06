# Verslinks en WordPress

Alle hoofdstukken bevatten kleine klikbare versnummers en HTML-ankers `boek-hoofdstuk-vers` (bijvoorbeeld `galaten-5-3`). De bestaande hoofdstuktitels, metadata en bestandsnamen blijven behouden. Er zijn geen aparte verspagina’s.

De volledige referentie staat in title, aria-label en data-reference; alleen het versnummer is zichtbaar (sup). Deze attributen zijn geen garantie voor indexering op de volledige referentie. Gebruik geen verborgen SEO-tekst.

Bij import in WordPress: behoud de HTML-ankers en interne fragmentlinks, zet Markdown om naar server-side HTML en controleer of de HTML-sanitizer de id-, title-, aria-label- en data-reference-attributen en sup-elementen bewaart. Gebruik één canonieke URL per hoofdstuk en neem alleen hoofdstuk- en boekpagina’s op in de sitemap. Zet bestaande Markdown-navigatielinks om naar de bijbehorende WordPress-URL’s. `verslinks.csv` is een technische index, geen verzameling pagina’s.

GitHub kan eigen ankerprefixen gebruiken; de definitieve WordPress-fragmenten moeten na import worden getest.

2 Korintiërs 12:3–4 is één gecombineerd tekstgedeelte met twee ankers. Niet aanwezige versnummers (Mattheüs 17:21, Marcus 9:44 en 9:46, Romeinen 16:24) zijn niet toegevoegd.

## Versstructuur

Elk vers heeft een `verse-span` met internationale USFM-boekcode, `data-verse-id`, `data-verse-org-ids` (alle gekoppelde vers-ID’s), Nederlandse referentie, boek, hoofdstuk en versnummer. De tekst staat in `verse-text`, het klikbare nummer in `verse-number`. Doorlopende tekst op een volgende regel krijgt dezelfde metadata zonder dubbel HTML-ID. Bewaar bij WordPress-import ook alle genoemde data-attributen, span-elementen en CSS-klassen. Test de Markdown-renderer en HTML-sanitizer; GitHub kan attributen verwijderen. De gecombineerde passage 2 Korintiërs 12:3–4 blijft één tekst met twee ankers.
