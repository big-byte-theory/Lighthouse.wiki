# Lighthouse: An LLM Catalogue

## Live View
[https://lighthouse-29v4.onrender.com/](https://lighthouse-29v4.onrender.com/)

## The Challenge
In regulated industries such as banking and pharmaceuticals, identifying suitable Large Language Models (LLMs) is a significant challenge. Businesses often struggle with determining which LLMs to consider and which to avoid. This issue is particularly pressing for market researchers, AI teams, and governance teams (including risk, tech, legal, and compliance) who need reliable information to make informed decisions. HorizonX Consultancy was looking for a team to create a centralized repository of LLM information, cataloguing over 400 models currently on the market, to help provide crucial insights such as release dates, creators, number of parameters, training data, and any associated lawsuits. 

Similar to how [Crunchbase](https://www.crunchbase.com/) leads in private company data, Lighthouse aims to be the largest and most comprehensive LLM database, akin to the [Stanford Database](https://crfm.stanford.edu/ecosystem-graphs/index.html?mode=table), offering invaluable data and analysis to guide users in selecting the most appropriate LLMs for their needs.

## Key Features
- **Comprehensive List of LLMs**: Detailed information on each model.
- **User-Friendly Interface**: Easy navigation and search.
- **Informative Matrix**: Comparing popular LLMs.

## Risk
- **Data Accuracy and Integrity:** If the data isn't monitored, inaccurate or outdated data might be presented to users.
- **API Dependency:** Reliance on external APIs (e.g., Stanford Database) for data could lead to issues if the API service goes down or changes its terms.
- **Scalability:** Due to the database size used, the platform might not scale well with a growing number of users and data.
- **User Adoption:** Due to the site being young, there may be a low user adoption or engagement due to lack of awareness or interest.

## Impact
- **Data Accuracy and Integrity:** If inaccurate or not succinct data is shown to users, they may lose trust in the platform, leading to decreased user engagement and retention.
- **API Dependency:** If there is a disruption in data availability from the API, it could affect the user experience and functionality of the platform.
- **Scalability:** To be able to scale the site for future traffic flow, cloud-based services that can dynamically scale resources based on demand may need to be implemented which would cause financial costs and technical debt.

## Commercialization Strategy
- **Affiliate Marketing Model**: Commission from LLM firms for leads.
- **Strengths**: Low start-up costs, passive income.
- **Weaknesses**: Tracking and attribution, competition.

## Market Expansion and Roadmap
- **Future Growth Areas**: Partner with firms for LLM deployment, develop a marketplace for engineers/consultants.
- **Continuous Improvement**: Integrate additional benchmarks, develop robust admin features, automate ETL pipeline updates.

## Project Setup
1. `git clone` the repo.  
2. Open 2 terminals and   
`cd frontend/` - for client-side of project  
`cd backend/` - for backend side of project  
3. `npm start` - project start locally with locally hosted database  
`npm run prod` - run project in production linked to cloud database  

### Scripts
`npm start` - project start locally with locally hosted database  
`npm run prod` - run project in production linked to cloud database  
`npm build` - build dist files for the project (frontend)  

## Technologies
Built with:
- **MERN Stack**: Built with MongoDB, Express.js, React and Node.js.
- **Styling**: Tailwind CSS
- **Graphs**: Plotly.js
- **Compiled with**: Vite

## License
This project is licensed under the MIT License.