# Modelování faktů pomocí predikátové logiky - Cheat Sheet

## Predikátová logika a fakta
- Predikátová logika popisuje fakta jako predikáty s rolemi a argumenty.
- Fakt = tvrzení o objektech v doméně vyjádřené predikátem.
- Praktická intuice: pokud lze fakt přečíst jako větu, lze jej i formalizovat.

## Omezení jedinečnosti a vazby
- Omezení jedinečnosti určuje, které role musí být jedinečné.
- Vazby 1:1, 1:n, n:1, m:n vyjadřují kardinalitu vztahu.
- Praktická intuice: kardinalita brání nechtěným duplicitám i chybám ve významu.

## Mandatorní (povinná role objektů)
- Mandatorní role znamená, že objekt musí v daném faktu vystupovat.
- Volitelná role připouští, že objekt může být bez vztahu.
- Praktická intuice: povinnost rolí odráží reálná pravidla domény.

## Pravidlo n-1 pro binární a ternární fakta
- Pravidlo n-1 říká, že u n-árního faktu musí být (n-1) rolí jednoznačně určeno.
- U binárního faktu to znamená jedinečnost jedné role vůči druhé.
- U ternárního faktu se jedinečnost vztahuje k dvojici rolí.
- Praktická intuice: pravidlo n-1 chrání význam faktu proti záměně rolí.

## Příklady predikátů
- Binární fakt: „Student si zapsal Kurz“ (role Student, Kurz).
- Ternární fakt: „Student navštěvoval Kurz s Hodnocením“ (role Student, Kurz, Hodnocení).
- Praktická intuice: příkladový predikát pomáhá ověřit správnost omezení.
