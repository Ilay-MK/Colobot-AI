# Colobot-AI

A collection of **CBOT** scripts that automate robot behavior in **Colobot**.
The repository includes ready‑to‑run examples, utility libraries, and documentation for creating custom AI agents.

## Features
| Feature | Description |
|---------|-------------|
| **Movement & Navigation** | Precise forward motion, turning, waypoint navigation, and obstacle avoidance. |
| **Resource Management** | Detect, collect, and deliver minerals, fuel, and other resources. |
| **Combat AI** | Simple targeting, weapon control, and retreat logic for defensive units. |
| **Construction Helpers** | Automated building of structures, bridges, and factories. |
| **Modular Library** | Reusable modules (`utils.cb`, `sensors.cb`, `energy.cb`) that can be imported into any project. |
| **Extensive Docs** | Inline comments, usage examples, and a `README.md` guide for each script category. |

## Installation

```bash
  git clone https://github.com/Ilay-MK/Colobot-AI.git
  cd Colobot-AI
```
# Copy desired .cb files into your Colobot `scripts/` folder

## Usage Example

```cbot
extern void object::Run()
{
    while (true)
    {
        MoveForward(10);
        Turn(90);
        if (DetectResource()) {
            Grab();
            MoveToBase();
            Drop();
        }

        if (energy < 0.2) Recharge();
    }
}
```
Place the script in `scripts/` and assign it to a robot in the game editor. The robot will patrol a square, collect resources, and return to base when energy is low.

## Contributing
- Fork the repository.
- Add or improve scripts in the appropriate folder.
- Ensure each file includes a header comment with usage instructions.
- Submit a pull request.

## License
MIT License – free to use, modify, and distribute.
