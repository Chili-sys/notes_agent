# Notes agent

Chatbot u terminalu koji pamti razgovor i upravlja bilješkama preko Claude API-ja (tool calling).

Alati: dodavanje, prikaz i brisanje bilješki. Bilješke se spremaju u 'notes.json'.

# Pokretanje

1. 'python3 -m venv venv && source venv/bin/activate'
2. 'pip install -r requirements.txt'
3. U '.env' upiši 'ANTHROPIC_API_KEY=kljuc
4. 'python notes_agent.py'
