# Create environment:
	python -m venv .venv
	pip install --upgrade flask
	pip freeze > requirements.txt

# Clones repository/Use the requirements:
	git clone <URL to Repo>
	cd <REPO>
	python -m venv .venv	# Linux/macOS: python3 -m venv .venv
	.venv\Scripts\activate	# Linux/macOS: source .Vene/bin/activate
	pip install -r requirements.txt

# Run flask:
	flask --app flask_auu run --debug
	
