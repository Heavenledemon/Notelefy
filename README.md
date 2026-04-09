# 📝 Notelefy

A sleek, responsive, and persistent Notes Application built with Vanilla JavaScript, HTML5, and CSS3. Notelefy allows users to quickly jot down thoughts, create multiple notes, and ensures they are saved locally even after a page refresh.

![Preview](images/notes.png)

## ✨ Features

- **Quick Creation**: Instantly generate new note blocks with a single click.
- **Auto-Save**: All changes are automatically persisted to `localStorage` as you type.
- **Editable Interface**: Direct on-screen editing using `contenteditable` attributes.
- **Delete Functionality**: Easily remove notes with a dedicated delete icon for each block.
- **Modern UI**: A premium design featuring vibrant gradients and smooth typography.

## 🚀 Tech Stack

- **HTML5**: Semantic structure and editable content areas.
- **CSS3**: Custom styling with linear gradients and responsive layouts.
- **JavaScript (ES6+)**: DOM manipulation and persistent storage logic via Web Storage API.

## 📂 Project Structure

```text
Notelefy/
├── images/             # Icons and assets (notes.png, edit.png, delete.png)
├── index.html          # Core application structure
├── script.js           # Logic for note creation, deletion, and storage
└── style.css           # Modern design system and layout
```

## 🛠️ Installation & Usage

1. **Clone the repository**:
   ```bash
   git clone <your-repository-url>
   ```
2. **Open the project**:
   Simply open `index.html` in any modern web browser to start using Notelefy.

## 💡 How it Works

- **Persistence**: Notelefy uses `localStorage.setItem("notes", ...)` to save the entire innerHTML of the notes container. When the page loads, `showNotes()` retrieves and restores it.
- **Dynamic Events**: Event delegation is used on the `notes-container` to handle delete clicks and input events for saving.

## 🎨 Design Aesthetics

- **Font**: Powered by [Poppins](https://fonts.google.com/specimen/Poppins).
- **Colors**: A vibrant blend of `#c1278e` and `#2a5298` for a premium look.
- **Interactivity**: Smooth hover states and intuitive editing experience.

---
<div align="center">
  Built with ❤️ for productivity. <br/>
  <b>Crafted by Paul.</b>
</div>
