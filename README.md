# Weather CLI Tool 🌤️

A simple Python command-line interface (CLI) tool that fetches the current weather for a given city.

## Overview

This project provides a lightweight CLI application to retrieve real-time weather information using a weather API. Built with Python, it demonstrates best practices for API integration, environment variable management, and command-line argument parsing.

## Features

- 🌍 Fetch current weather data for any city
- 🔐 Secure API key management using environment variables
- 📊 Clean, formatted weather output
- ⚡ Fast and lightweight
- 🛠️ Easy to use command-line interface

## Prerequisites

- Python 3.7 or higher
- A weather API key (e.g., from [OpenWeatherMap](https://openweathermap.org/api))

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/mwozniak10/my-test-weather-cli-python.git
   cd my-test-weather-cli-python
   ```

2. Install required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Create a `.env` file in the project root:
   ```bash
   cp .env.example .env
   ```

4. Add your weather API key to the `.env` file:
   ```
   WEATHER_API_KEY=your_api_key_here
   ```

## Usage

Run the CLI tool with a city name:

```bash
python main.py --city "London"
```

Or use the short form:

```bash
python main.py -c "New York"
```

## Example Output

```
Weather in London:
Temperature: 15°C
Conditions: Partly Cloudy
Humidity: 65%
Wind Speed: 12 km/h
```

## Project Structure

```
my-test-weather-cli-python/
├── .env                    # Environment variables (not tracked)
├── .env.example           # Example environment file
├── .gitignore             # Git ignore rules
├── README.md              # This file
├── requirements.txt       # Python dependencies
├── main.py                # Main CLI application
└── docs/
    └── reference_guide.md # Library documentation reference
```

## Dependencies

- **requests**: HTTP library for making API calls
- **python-dotenv**: Environment variable management
- **argparse**: Command-line argument parsing (built-in)

## Development

### Running Tests

```bash
python -m pytest tests/
```

### Code Style

This project follows PEP 8 style guidelines. Format your code using:

```bash
black main.py
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the [MIT License](LICENSE).

## Roadmap

See the [Next Steps: Feature Roadmap](../../issues/1) issue for planned features and improvements.

## Resources

- [OpenWeatherMap API Documentation](https://openweathermap.org/api)
- [Requests Documentation](https://requests.readthedocs.io/)
- [Python-dotenv Documentation](https://github.com/theskumar/python-dotenv)

---

Built with ❤️ using Python
