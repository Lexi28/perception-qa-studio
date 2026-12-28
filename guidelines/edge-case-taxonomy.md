# Edge-case taxonomy

## Defect type: what is wrong with the label
| Tag | Definition |
| --- | --- |
| `missed_object` | Annotatable object with no label |
| `loose_box` | More than 10% background padding on any edge, or box extends past the agreed extent |
| `wrong_class` | Object labelled as the wrong category |
| `unannotatable` | Cannot be reliably verified; exclude from training |

## Root cause: why it may have happened
| Tag | Definition |
| --- | --- |
| `none` | No visual cause identified |
| `glare_saturation` | Sun, headlights or reflections wash out edges |
| `partial_occlusion` | 30 to 80% hidden but still identifiable |
| `sensor_blur` | Motion, focus or droplets blur edges |
| `spray_reflection` | Wet road or spray creates false shapes |

## Severity
- `critical`: affects safety-relevant classes, such as a missed pedestrian or wrong sign.
- `major`: a repeated rule breach or visual failure that affects detection or box position.
- `minor`: slight box drift or a case needing a clearer rule.

## Object and action
- `object_class`: the type of object, such as `pedestrian` or `speed_sign`.
- `object_id`: the box ID, or `new_` plus a rough location for a missed object.
- `action`: `add` for missed objects, `redraw` for loose boxes, `relabel` for wrong classes, `exclude` for unannotatable.

## Box rules
- Box traffic lights facing any direction if the head is clearly identifiable. Don't include poles.
- Box each sign face separately. Don't include poles.
- For vehicles behind poles, draw one box around the whole visible vehicle.
- Vans count as `car`. Trucks are `truck`.
- Umbrellas aren't part of a person box. Small carried items such as bags and canes can stay in.
- Skip objects too small to identify when zoomed in.

## Annotatability
`true` when class and approximate extent can be confirmed from this or adjacent frames without guessing. Otherwise `false`, with defect type `unannotatable`.
