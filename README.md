# QR Code Generator

A lightweight Node.js CLI tool that generates a QR code image from a user-provided URL and saves the input URL to a text file.

## Features

- Prompts for or accepts a URL via the terminal
- Generates a PNG QR code image from the entered URL
- Saves the entered URL to `URL.txt` for reference

## Prerequisites

- [Node.js](https://nodejs.org/) (v16 or higher recommended)
- npm (included with Node.js)

## Installation

1. Clone the repository:
   ```bash
   git clone [https://github.com/Umer-Sial/Qr-CodeGenerator.git](https://github.com/Umer-Sial/Qr-CodeGenerator.git)
   cd Qr-CodeGenerator

   Qr-CodeGenerator/
├── index.js          # Main application script
├── nfcPortal-qr.png  # Sample generated QR code image
├── package.json      # Project metadata and dependencies
├── package-lock.json # Locked dependency versions
├── README.md         # Project documentation
├── URL.txt           # Saved input URL
└── .gitignore        # Ignored files and folders (node_modules, .env)
