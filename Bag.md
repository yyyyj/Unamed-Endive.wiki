If you need to use the bag through the scripting, this could be what you are looking for :

In `register.py` L47-53, a dict is defined to select easily a pocket, without knowing by heart all the ids :

```py
POCKETS = {
    "Objets": 0,
    "Soins": 1,
    "Balls": 2,
    "Objets rares": 3,
    "Fourre-tout": 4
}
```

The bag is composed of 5 different pockets, each can hold as many objects as you want, but beware, when adding an object to a pocket, they are not stacked !  
They are grouped by id, and when an object is put in a pocket, it can only be used or thrown (just one or all), you can not move them around !

Through the scripting engine, it is possible to get an object from the bag and remove it (or add a new one) just by knowing its id. No need to know where it is located.