# Sync vs Async API Caller

A Python demonstration project comparing synchronous and asynchronous API calls using GitHub's public API.

## Overview

This project showcases the performance difference between synchronous (using `requests`) and asynchronous (using `aiohttp`) HTTP requests in Python. It fetches public repository data from GitHub's API to demonstrate real-world application.

## Features

- Synchronous API calling using `requests` library
- Asynchronous API calling using `aiohttp` library
- Performance comparison between sync and async approaches
- GitHub API integration
- Real-time execution timing

## Requirements

- Python 3.7+
- requests
- aiohttp
- nest_asyncio

## Installation

Install the required packages using pip:

```bash
pip install requests aiohttp nest_asyncio
```

## Usage

The project contains a Jupyter notebook (`sync_async.ipynb`) that demonstrates both synchronous and asynchronous API calls.

To run the code:

1. Open the Jupyter notebook
2. Execute all cells
3. Compare the execution times between sync and async calls

## Performance Results

Based on sample execution:
- Synchronous execution time: ~2.02 seconds
- Asynchronous execution time: ~0.19 seconds

This demonstrates that asynchronous execution is approximately 10x faster in this scenario.

## API Details

The project uses the GitHub API endpoint:
```
https://api.github.com/users/github/repos
```

This endpoint returns public repository data from GitHub's organization account.

## Contributing

Feel free to fork this repository and submit pull requests for improvements.

## License

This project is open source and available under the MIT License.