---
date: 2026-11-23
author: n7x3n
---

# Flexbox

## parametry pro flex obal

- **display**
    - ``inline-flex``, ``flex``
    - vytváří flex

- **flex-direction**
    - ``row``, ``row-reverse``, ``column``, ``column-reverse``
    - nastavuje směr, kterým jdou položky - v řádku, nebo ve sloupci

- **justify-content**
    - ``flex-start``, ``flex-end``, ``center``, ``space-between``, ``space-around``
    - nastavuje rozložení a zarovnání prvků, podél hlavní osy
    - hlavní osa se mění v závislosti na ``flex-direction`` - když je ``row`` -> je vodorovná

- **align-items**
    - ``flex-start``, ``flex-end``, ``center``, ``stretch``, ``baseline``
    - to samé, co ``justify-content`` akorát pro vedlejší osu - opačnou, co je nastavená ve ``flex-direction``

- **flex-wrap**
    - ``wrap``, ``nowrap``, ``wrap-reverse``
    - výchozí je ``nowrap``
    - kontroluje zalamování na další řádek při smršťování kontejneru

- **align-content**
    - ``flex-start``, ``flex-end``, ``center``, ``stretch``, ``space-between``, ``space-around``
    - výchozí: ``stretch``
    - stejný jako align-items, ale pouze v případě zalamování a že má kontejner pevně nastavenou výšku
    - funguje jenom když ``flex-wrap: wrap;``
    - až moc specifický, málo používaný =)

- **gap**
    - velikosti v ``px``, ``rem``, ``em``, ``%``
    - určuje velikosti mezer mezi prvky horizontálně i vertikálně

## parametry pro flex prvek

- **flex-grow**
    - ``0``, ``1``, ``2``...
    - určuje prioritu k prvku, který má obsadit zbytek volného místa
    - default je ``0``, tzn. pokud dám ``1`` jednomu prvku, obsadí zbytek volného místa
    - zbytek volného místa se vždycky rozdělí podle tohohle čísla u všech prvků

- **flex-shrink**
    - ``0``, ``1``, ``2``...
    - výchozí je ``1``
    - určuje prioritu zmenšování prvku
        - s ``2`` se smršťuje rychleji, než ostatní
        - s ``0`` se smršťovat nebude vůbec

- **flex-basis**
    - ``auto`` nebo hodnota v ``px``, ``em``, ``rem``, ``%``
    - určuje počáteční velikost prvku
    - určuje velikost prvků před rozdělováním pomocí ``flex-shrink`` a ``flex-grow``
    - přepisuje ``width``  nebo ``height`` u prvku (záleží na ``flex-direction``)

- **order**
    - ``-1``, ``0``, ``1``, ``2``....
    - výchozí je ``0``
    - určuje pořadí
    - čím menší číslo, tím je blíž začátku

- **align-self**
    - ``flex-start``, ``flex-end``, ``center``, ``stretch``, ``baseline``
    - stejně jako ``align-items``, jenom to platí pro jeden prvek