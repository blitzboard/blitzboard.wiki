```
Meeting :meeting date:2021-01-20 time:15pm

Meeting -> Participants
Meeting -> Agenda
Meeting -> Todo

Participants :participants
Agenda :agenda
Todo :todo

Participants -> person1
Participants -> person2

person1 :person
person2 :person

Agenda -> item1
Agenda -> item2
Agenda -> item3

item1 :item
item2 :item
item3 :item

Todo -> todo1
Todo -> todo2
Todo -> todo3

todo1 :todo
todo2 :todo
todo3 :todo

```

```json
{
  "node": {
    "icon": {
      "person": "f3a0",
      "meeting": "f47c",
      "graph": "f341"
    },
    "saturation": "100%",
    "brightness": "37%"
  },
  "edge": {
    "length": {
      "distance": "value"
    },
    "width": {
      "flow": "throughput"
    },
    "saturation": "0%",
    "brightness": "62%"
  },
  "layout": "hierarchical",
  "layoutSettings": {
    "direction": "LR",
    "sortMethod": "hubsize",
    "shakeTowards": "roots"
  }
}
```