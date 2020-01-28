To understand the timeline of this project, check the [About page](https://metabolicatlas.org/about).

### Development guidelines
We follow the [NBIS development guidelines](https://github.com/NBISweden/development-guidelines).


### Testing

#### Frontend
E2E testing is implement with [cypress](https://www.cypress.io). To run the tests, install cypress (outside the project)
```
$ npm i -g cypress
```
start up the stack (locally) and open cypress to run the tests
```
$ cd frontend
$ npx cypress open
```