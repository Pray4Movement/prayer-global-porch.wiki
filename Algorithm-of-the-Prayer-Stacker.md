This is the logic flow for the algorithm to produce the list of randomized/personalized prayers and facts. 

```mermaid
graph TD;
    A[Location grid ID]-->B;
    B[Builds Stacker - list of facts about the location]-->C;
    C[Creates Customized Prayers for Concepts]-->D;
    D[Shuffles Concepts Order]-->E;
    E[Deduplicates List] -->F;
    F[Reduces list to 8 elements] -->G;
    G[Adds Facts into Specific Positions]-->H;
    H[Clean and Return];
```