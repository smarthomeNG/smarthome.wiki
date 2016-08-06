# Relative Item Referenzen (ab Release 1.3)

Ab Release 1.3 von SmartHomeNG werden relative Item Referenzen unterstützt.


----------------------

Suggestion for implementation:
- relative references start with a point (.)
- To reference a level higher, a point has to be added for every level
- relative parts of a path can be added to the point(s).

For instance, if you have an item subtree in the following form:

```
[level_1]
    [[level_2]]
        [[[item_1]]]
            eval_trigger = 
           [[[[subitem_1]]]]
        [[[item_2]]]
           [[[[subitem_2]]]]

```

the ``eval_trigger`` statement can reference
- ``level_1.level_2.item_1``-> ``.``
- ``level_1.level_2.item_1.subitem_1`` -> ``.subitem_1``
- ``level_1.level_2``-> ``..``
- ``level_1.level_2.item_2`` -> ``..item_2``
- ``level_1.level_2.item_2.subitem_2`` -> ``..item_2.subitem_2``
- ``level_1``-> ``...``

