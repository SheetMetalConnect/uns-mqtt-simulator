# Test the simulator

Run the simulator and its tests without Docker, with Python 3.10 or newer:

```bash
pip install -e ".[dev]"
pytest
metalfab-sim run --level 3
metalfab-sim subscribe
```
