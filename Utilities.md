# `TargetUtils`
| Method | Description |
| ------ | ----------- |
| `getClickLocation(player, level, distance)` | Returns the clicked position of the player scaled by the distance. |
| `getClickedBlock(player, level, distance = 999999)` | returns the first block with a collider with a max distance of `distance`. |

# `Vec3Utils`
| Method | Description |
| ------ | ----------- |
| `uniform(length)` | returns a vec3 with all axis being `length` |

# `DataComponentUtils`
| Method | Description |
| ------ | ----------- |
| `toggleStack(stack)` | Changes the `TOGGLE` component to the opposite of the current. If it doesn't exist, sets it to true. |