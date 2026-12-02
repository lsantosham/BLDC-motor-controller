# software

Host-side tools that run on a PC, not on the controller:

- Telemetry viewers and tuning GUIs (live phase currents, bus voltage, temperatures)
- Serial / CAN command-line tools for configuring the controller
- Test-bench automation (e.g. driving a power supply or electronic load)
- Data analysis scripts for logs and scope captures

Give each tool its own subfolder (`software/<tool-name>/`) with a short README covering what it does and how to run it.
For Python tools, include a `requirements.txt` or `pyproject.toml`; virtual environments are not committed.
