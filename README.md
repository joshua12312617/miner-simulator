# Miner Simulator

Mine ore in a 2D Godot game, then choose how the warehouse furnace processes it. Two scheduling policies let you compare which ore earns coins first when several stacks are waiting.

## Run the game from source

1. Download [Final_source.zip](Final_source.zip) and extract it. If you downloaded the entire GitHub repository as a ZIP, extract the inner `Final_source.zip` as well.
2. In **Godot 4.4 or newer**, choose **Import** in the Project Manager and select `new-game-project/project.godot`.
3. Open **New Game Project**, wait for asset import to finish and press **F5** to run the main scene.

The project uses Godot's **Forward+** renderer. On Windows, `OS_GAME_FINAL.console.exe` is a console launcher. Its companion `OS_GAME_FINAL.exe` is missing from this checkout, so use the Godot project above.

## Controls

| Key | Action |
| --- | --- |
| `W` `A` `S` `D` or arrow keys | Move |
| `Space` | Attack / mine |
| `I` | Toggle player inventory |
| `O` | Toggle warehouse inventory |
| `P` | Toggle cart inventory |
| `U` | Toggle upgrades |
| `1` | Start first-come, first-served processing |
| `2` | Start non-preemptive priority processing |

## Compare the two policies

1. Collect ore of different rarities. Enter the warehouse area while the furnace is idle to transfer your inventory.
2. Press `O` to inspect the stacks. For a visible difference, put a lower-priority stack ahead of a higher-priority one.
3. Press `1` and watch which stack finishes first. Wait for the furnace to finish, collect a similar batch and repeat with `2`.

| Policy | Processing order |
| --- | --- |
| First-come, first-served (FCFS) | Occupied warehouse slots in their existing order |
| Non-preemptive priority | Stacks sorted by rarity, from `legend` to `epic` to `rare` to `common` |

Ore of the same type can merge into a single stack. The furnace processes each stack fully before moving on, so FCFS here approximates arrival order **by stack**. While a batch is running, the warehouse blocks new deposits and ignores attempts to start another run.

## Explore the source

Inside `new-game-project/`, start with `assets/warehouse_inv.gd` for the keyboard shortcuts, `scene/warehouse.gd` for inventory transfers and `warehouse_manager.gd` for the two algorithms. Both call `process_items`, which waits for each item's processing time and awards coins.
