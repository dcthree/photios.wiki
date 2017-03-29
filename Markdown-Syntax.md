# Markdown syntax for Photios translations and notes

Basic Markdown syntax is covered at <https://daringfireball.net/projects/markdown/syntax>, and you can use these conventions in translations and notes. Photios Online extends these by adding some special syntax for links. 

## Places
Pleiades links are already very simple, so just use the Pleiades URI, e.g. 
```
[Athens](https://pleiades.stoa.org/places/579885)
```
which will produce [Athens](https://pleiades.stoa.org/places/579885).

## Cross-references
Link to other Photios entries by constructing a link like `photios:α;18`, e.g. 
```
[Ἀβακέως](photios:α;18)
```
which will produce [Ἀβακέως](https://dcthree.github.io/photios/#urn_cts_greekLit_tlg4040_lexicon_dc3_α_18).

## Harpokration
Note: we are in the process of retrofitting Harpokration IDs. They will be in a form similar to Photios.

## Suda
Link to Suda translations via a link like `suda:alpha;18`, e.g. 
```
[Ἄβαρις](suda:alpha;18)
```
which will produce [Ἄβαρις](http://www.stoa.org/sol-entries/alpha/18).

## TLG
Link to TLG citations via a link like `tlg:0012;001;13.6`, e.g. 
```
[Hom. Il. 13.6](tlg:0012;001;13.6)
```
which will produce [Hom. Il. 13.6](http://stephanus.tlg.uci.edu/Iris/inst/browser.jsp#doc=tlg&aid=0012&wid=001&ct=~y13z6&l=40&td=greek&links=tlg)