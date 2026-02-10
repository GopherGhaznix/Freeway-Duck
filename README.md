# 🦆 Duck: Advanced Profanity Censor for Freeway

**Duck** is a powerful plugin for [Freeway](https://tryfreeway.com) that intelligently detects and censors profanities in your voice transcriptions. 

## ✨ Features

**Custom Word List** via `better-profanity` for maximum control.
- **🚫 Block Entire Sentence**: Toggleable mode to remove the entire sentence containing a profanity instead of just masking the word.
- **🎨 Customizable Censorship**: Choose your own censor character (e.g., `*`, `#`, `[CENSORED]`).

## 🚀 Installation

1.  **Download/Clone** this repository.
2.  Move the `Freeway-Duck` folder into your Freeway Plugins directory:
    - **macOS**: `~/Library/Application Support/Freeway/Plugins/`
3.  Restart Freeway or refresh the Plugins list in **Preferences → Plugins**.
4.  Toggle **Duck** to ON. Freeway will automatically install the necessary Python dependencies (`alt-profanity-check`, `better-profanity`).

## ⚙️ Configuration

Once enabled, you can customize Duck in the plugin settings:

| Setting | Description | Default |
| :--- | :--- | :--- |
| **Enable Profanity Filtering** | Quickly toggle the filter without disabling the plugin. | `Enabled` |
| **Censor Character** | The character used to mask profanities. | `*` |
| **Custom Profane Words** | Comma-separated list of specific words you want to block (case-insensitive). | (Empty) |
| **Block Entire Sentence** | Removes the whole sentence if a profanity is detected. | `Disabled` |

## 🤝 Contributing

Built with ❤️ by the Freeway community. Feel free to submit issues or pull requests to improve the detection models or add new features!

---
*Powered by [Freeway](https://tryfreeway.com)*
