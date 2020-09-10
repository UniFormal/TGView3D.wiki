We use JSON to represent the graphs.
Such a file consists of an node array and an edge array.

```json
{
    "nodes": [
        {
            "id": "MiKoMH/AI/source/prolog/en/logic-programming-intro.tex",
            "color": "#0000ff",
            "label": "logic-programming-intro"
        },
        {
            "id": "MiKoMH/AI/source/prolog/en/facts-rules.tex",
            "color": "#0000ff",
            "label": "facts-rules"
        }
     ],
     "edges": [
        {
            "id": "MiKoMH/AI/source/prolog/en/facts-rules.tex??MiKoMH/AI/source/prolog/en/logic-programming-intro.tex",
            "style": "include",
            "to": "MiKoMH/AI/source/prolog/en/facts-rules.tex",
            "from": "MiKoMH/AI/source/prolog/en/logic-programming-intro.tex",
            "label": ""
        }
     ]
}
```

It is easy to add new fields to the JSON in the future but for now, we use the following:



