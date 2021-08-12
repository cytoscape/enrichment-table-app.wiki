Enriched terms will be presented in the Enrichment Table with the following columns:
* **source**: Datasource for the term
* **term id**: native namespace
* **term name**: Name of the parameter
* **description**: Description of the parameter
* **adjusted p-value**: Hypergeometric p-value after correction for multiple testing.
* **query size**: Number of genes that were included in the query.
* **background size**: Total number of known genes in the universe 
* **term size**: Number of genes that are annotated to the term
* **intersection size**: Number of genes in the query that are annotated to the corresponding term
* **precision**:  Proportion of genes in the input list that are annotated to the function
* **recall**: Proportion of functionally annotated genes that the query recovers
* **intersecting genes**: Element in this list correspond to query genes and are in the same order as the genes in "genes_metadata" -> "query" -> `query_name` -> "ensgs".
![Enrichment Panel](https://github.com/cytoscape/enrichment-table-app/blob/main/docs/step%3D1.png)


**To read about these parameters, refer to the [g:GOSt API documentation](https://biit.cs.ut.ee/gprofiler/page/apis).**

You could export the values of the test to a CSV by clicking on the **Export Button** on the Enrichment panel.