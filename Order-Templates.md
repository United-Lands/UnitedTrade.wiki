# Order Templates

Order templates are loaded from all YAML files in the `\order_templates\` directory of the plugin. There can be as many files as desired to organize your order templates.

Each order template must follow this pattern:

```
unique-order-template-key:
  timelimit: <number_in_seconds>
  random-descriptions:
    - "Example flavour text 1"
    - "Example flavour text 2"
    - "Example flavour text 3"
  order-items:
    arbitrary-key-1:
      materials:
        - <material_group_name>
      unitsize: <number>
      units: <number>-<number>
    arbitrary-key-2:
      materials:
        - wood.common.planks
      unitsize: 16
      units: 2-4
    arbitrary-key-3:
      materials:
        - wood.common.parts
      unitsize: 16
      units: 1-3
```