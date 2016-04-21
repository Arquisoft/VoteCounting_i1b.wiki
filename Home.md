Welcome to the VoteCounting_i1b wiki!


Proyect structure:

VotingResultsModel: Contains the model of the application that will be used by both rest and gui.

VotingResultsREST: REST service returning information about the results.

VotingResultsWeb: Representation of the data obtained from the REST.


To use:

- cd VoteResultsModel
- mvn install

- cd VoteResultsREST
- mvn spring-boot-run

- cd VoteResultsWeb
- mvn spring-boot-run