## Purpose
I want to build a project that allows me to demonstrate various practices that lead to high reliability, like:

- Exception and error handling in React and Spring
- Contextual Logging to Splunk from React and Spring
- Proactive monitoring
- Container health checks
- Working test integration with builds

## Idea
Pick six Pokemon.  Allows the user to search for and select six Pokemon and save them as a team.  Allows for searching for teams by name.

## Stack
- UI: Create React App / useReducer & useContext for state / AWS S3 for hosting
   - [Deploy Create React App to S3](https://www.youtube.com/watch?v=SHN48wTEQ5I)
   - To deploy, use `npm run build` in the console, then go to the S3 bucket in AWS and upload all the contents of the /build folder
- API: Spring Boot / restTemplate for API calls / hibernate for persistence / AWS EC2 for hosting
   - [Deploy Spring Boot App to Ec2](https://www.youtube.com/watch?v=w7zDItQBo4c)
- DB: Dynamo DB / AWS
- Pokemon data source: [okeapi.co/api/v2/pokemon/charmander](https://pokeapi.co/)
- Monitoring: Dynatrace free version?
- Logging: Splunk
- Source control: github
- Build/Deploy
  - S3: Manual
  - EC2: TBD
  - Dynamo: AWS UI
- Automated testing: Selenium/Cypress

## Management
- PokemonTeamApp@gmail.com
- [deployed ui](http://pokemon-team-app-ui.s3-website.us-east-2.amazonaws.com/)
- S3 bucket pokemon-team-app-ui
- [github repo](https://github.com/FlyingMillennial/pokemon-team)