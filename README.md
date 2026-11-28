# 🏟️ Masar (مسار) — Smart Stadium Assistant

An Arabic AI chatbot that helps football fans find their way inside the stadium. Fans enter their ticket number and Masar guides them to their **gate, seat and parking spot**, and answers common stadium questions.

🏆 **Finalist — AI League by SCAI 2025** (team project)

🔗 **Live demo:** [rimasadev.github.io/masar](https://rimasadev.github.io/masar/)

---

## ✨ Features
- 🎟️ **Ticket lookup:** type a ticket number and get your gate, block, row, seat and parking area
- 💬 **Arabic FAQ chatbot:** answers questions about gates, exits, services and match info
- 🧠 **Fine-tuned language model:** T5-small trained on Arabic stadium Q&A data
- 📍 **Location-aware answers:** distance to the nearest exit using the Haversine formula
- 🌗 Responsive landing page with light and dark mode

## 🛠️ Tech Stack
| Layer | Tools |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| AI / NLP | Hugging Face Transformers (T5-small), PyTorch |
| Data | Pandas, SQLite, CSV datasets |
| Frontend | HTML, CSS, JavaScript |

## 📂 Project Structure
| File | Description |
|---|---|
| `index.html` | Landing page and interactive chat demo (served on GitHub Pages) |
| `app.py` | FastAPI server with the `/chat` endpoint |
| `model.py` | Loads the trained model and generates answers (FAQ + ticket lookup) |
| `train_masar_model.py` | Fine-tunes T5-small on the stadium Q&A dataset |
| `tickets_interactive_model.py` | Command-line ticket lookup tool |
| `dataset.csv` | Sample ticket records (30k rows) |
| `dataset1.csv` | Arabic FAQ question/answer pairs |
| `chatbot_dataset.csv`, `masar_smart_dataset.csv` | Training data for the chatbot |
| `script.js`, `style.css`, `index1.html` | Early version of the chat interface |

## ▶️ Run Locally
```bash
pip install fastapi uvicorn transformers torch pandas requests beautifulsoup4 nest_asyncio
python train_masar_model.py   # trains the model and saves it to masar_model11/
python app.py                  # starts the API server
```
> The trained model folder (`masar_model11/`) is not included in the repo because of its size. Run the training script first.

## 👩‍💻 Author
**Rimas Abdulrhman** · [GitHub](https://github.com/RimasADev)
