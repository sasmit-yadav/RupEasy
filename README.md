# RupEasy

**A small-loan website that connects borrowers with lenders.** It is a learning project, built with HTML, CSS and JavaScript, a Node.js and MongoDB API, and a small Python service for credit scores.

## What it does

- **Borrowers** check a credit score, compare lenders, apply for a loan and follow its status.
- **Lenders** set their interest rate and limit, then approve or reject the applications they receive.
- Both can message each other.

## What is in this repository

| Folder | What it holds |
| --- | --- |
| [`frontend`](frontend) | The website, in plain HTML, CSS and JavaScript |
| [`backend`](backend) | API in Express, with MongoDB |
| [`ml_model`](ml_model) | Credit-score service in Flask, with a scikit-learn model |

## Run it

You need Node.js, Python and a MongoDB database.

```bash
git clone https://github.com/sasmit-yadav/RupEasy.git

# API: put your database address in backend/.env as MONGO_URI first
cd RupEasy/backend
npm install
node index.js

# Credit-score service, in a second terminal
cd RupEasy/ml_model
pip install -r requirements.txt
python app.py             # http://localhost:5001
```

Then set both addresses in [`frontend/config.js`](frontend/config.js) and open `frontend/index.html`.

## Limits

This is a demo, so do not enter real details.

- The credit-score model learned from made-up data. It is not a real credit score.
- Passwords are not hashed yet, and the API does not check who is calling it.
