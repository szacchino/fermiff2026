# Progetto Futuro 2026 - ITT E. Fermi Francavilla Fontana

0. Aprire il terminale
1. Creare una cartella di progetto e posizionarsi all'interno
2. eseguire il comando `code .` per aprire VSCode all'interno della cartella
3. Creare un **virtual environment**
    ```bash
    python -m venv .venv
    ```
    in questo modo creiamo un virtual environment chiamato `.venv` in cui installare le nostre librerie.
4. Attivare il virtual environment
    ```bash
    .venv/Scripts/activate
    ```
    
    oppure con (per macos/linux)

    ```bash
    source .venv/bin/activate
    ```

# Installazione delle librerie

Eseguire

```
pip install -U langchain langchain-google-genai langchain-mistralai langchain-cerebras langchain-openai pytelegrambotapi python-dotenv
```

# Registrazione su Cerebras

Andare sul sito di [Cerebras](cloud.cerebras.ai) e:
1. autenticarsi
2. riempire il form conoscitivo
3. scegliere il piano free
4. copiare il token
