## Possible features
- integrations
 - linked in app 
 - github app 

- cover letter writer
 - upload your CV to act as base information

- practice interview
 - LLM to act as interviewer
 - text to speech to generate voice prompts
 - speech to text to parse intervewee responses

- suggested jobs
  - learn about applicants background
  - hit apis of job sites (if available)
  - scraping job sites
  - email notifications
  - UI for suggested jobs

- job tracker db
 - where have you applied, what stage are you at, what feedback do you get
 - alerts about stuff you need to do
  - comms templates

- company research
 - recommended companies - suggested fit

- gamification, making it fun, not feel like work

## Initial tasks

### initial auth
- user can login with github
- user can login with linked in

### suggested jobs worker
- research places jobs live
- seek and trademe rsearch apis vs scraping
- proof of concept - run script, see a bunch of job data in terminal
- store potential jobs in db

### company research
- run script give company url as arg
- reads their website, save it locally
- chunk it up and send pieces to LLM for analysis
- hit local version of llama use 

#### questions
- user can ask LLM questions about the company