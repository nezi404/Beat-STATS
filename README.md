# WELCOME TO BeatSTATS

## <ins>What is it?
BeatStats is a project that uses **Agno AI agents** to offer a custom experience for analyzing
and visualizing your musical data. The application allows you to access detailed insights about
your _(or your friends')_ musical habits stored on **LastFM**, retrieving up-to-date info
regarding artist and  songs straight from the Web and generate graphs based on the information
gathered.

## <ins>Features
### Integration with the LastFM API
The application uses the LastFM API to access user's scrobbling data, as well as their
friends'. Scrobbles represent tracks listened, allowing a detailed analysis on people's musical
taste and listening behaviour through time

### Retrieving of musical information on the Web
In addition to LastFM, the BeatStats can also search on the internet to collect information
about songs, albums and artists. This includes biographies, entire discographies, album
reviews, new releases and events related the user's top artists.

### Personalized graphs creation
Based on the collected data, the application is able to make musical preferences visualizable.
Which means the user can see graphs on their most listened artists, favourite songs through
time, and compare scrobbles between themselves and their friends, helping on understanding
listening habits and musical preferences on a more intuitive and dynamic way. 

## <ins>How to run

### Install the requirements
We recommend you create a virtual environment for this
```
python -m venv venv
```

Then run this command to install all the necessary packages
```
pip install -r requirements.txt
```
### Install the Agent-UI
Install the front-end for the AgentOS. It is required to have Node.js pre installed
```
npx create-agent-ui@latest
```

### Run agente-ui
Initialize the application frontend
```
cd agent-ui
npm run dev
```

### Run agenteOS
Initialize the application backend
```
python main.py
```
