# Random Password Generator

A lightweight, Python-based GUI application built with Tkinter that generates strong and secure random passwords. Users can customize the password length and easily copy the generated text directly to their clipboard.

## Features

- **Customizable Length**: Choose password lengths ranging from 4 to 32 characters using an intuitive spinbox.
- **Strong Randomization**: Blends uppercase letters, lowercase letters, digits, and special symbols dynamically.
- **One-Click Copy**: Built-in clipboard integration to quickly copy passwords without manual selection.
- **Clean User Interface**: Simple and responsive graphical user interface.

## Prerequisites

Before running the project, ensure you have Python installed on your system. You will also need the `pyperclip` library for the clipboard functionality.

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Random-Password-Generator
   ```

2. **Install dependencies:**
   ```bash
   pip install pyperclip
   ```
   *Note: `tkinter` and `string` come pre-installed with standard Python distributions.*

## Usage

Run the main Python script to launch the interface:

```bash
python ran_pass_gen.py
```

1. Select your desired password length using the spinbox.
2. Click the **Generate Password** button.
3. Click **Copy to Clipboard** to save it for immediate use.

## Technologies Used

- **Python 3**
- **Tkinter**: For graphical user interface design.
- **Pyperclip**: For seamless clipboard interactions.
- **Random & String Modules**: For securing random character generation.
-
