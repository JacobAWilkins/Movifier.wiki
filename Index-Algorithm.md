Indexes the first 1000 movies of the movies_metadata.csv dataset. The number of movies indexed can be changed by altering the altering the boundary of the counter. Movies are saved as **[documents](https://github.com/JacobAWilkins/Movifier/wiki/Data-Structures#documents-structure)** and the terms are saved into an **[inverted index](https://github.com/JacobAWilkins/Movifier/wiki/Data-Structures#inverted-index-structure)**. The movies are stored in JSON files to allow for easy indexing and searching.
```
with open('/home/JacobWilkins/Movifier/movies_metadata.csv', newline='') as csvfile:
    reader = csv.DictReader(csvfile)
    counter = 0
    # index each movie by title and description
    for row in reader:
        doc_id = row['original_title']
        body = row['overview']
        mc.index(doc_id, {'text': body})
        counter += 1
        if counter > 1000: # only index first 1000 rows
            break
```