Welcome to the AutoPent Wiki!

📌 About AutoPent

AutoPent is an automated web penetration testing tool that sequentially executes multiple attack phases. It currently supports SlowHTTPTest for DoS attacks and Nmap for vulnerability scanning. The tool is configurable and designed to be easily extended with additional pentesting tools.

🚀 Features

Automated attack execution for multiple targets.

Sequential attack phases, starting with SlowHTTPTest followed by Nmap scanning.

Flexible configuration using config/ files.

Logging system with structured output per target.

Easily extendable to add more attack tools.

📂 Repository Structure

AutoPent/
│── config/
│   ├── slowhttp.sh      # Configuration file for SlowHTTPTest
│   ├── nmap.sh          # Configuration file for Nmap
│── logs/
│   ├── slowhttp/        # Logs for SlowHTTPTest
│   ├── nmap/            # Logs for Nmap
│── autopent.sh          # Main script
│── README.md            # Documentation
│── LICENSE              # License file

📜 Documentation

For detailed documentation, including installation, configuration, and usage, please refer to the README file in the repository.

📌 Getting Started

Clone the repository:

git clone https://github.com/yourusername/AutoPent.git
cd AutoPent
chmod +x autopent.sh

Install dependencies:

sudo apt install slowhttptest nmap curl gawk

Edit configuration files in config/ to define your targets and attack parameters.

Run the tool:

./autopent.sh

🚀 Future Roadmap

Adding more attack tools (e.g., Nikto, Metasploit, SQLMap).

Implementing a web-based UI for easier configuration.

Improving logging and result analysis.

⚠️ Disclaimer

This tool is for educational and research purposes only. Unauthorized use against any target without explicit permission is illegal. The developers are not responsible for any misuse of this tool.

📜 License

This project is licensed under the MIT License - see the LICENSE file for details.

