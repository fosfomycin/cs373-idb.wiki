## Back-End Implementation

For the search feature we make a call to the API for our search query. Using the search query as the input, we split the query into multiple words if there is more than one word in the query. We then create a loop, shown below that first find combinations of words, starting with going through all the words at once to just searching with only one of the words. 
  
    query_params = request.args.to_dict()
    print(query_params['query'])
    words = query_params['query'].split()
    combos = []
    for i in range(len(words), 0, -1):
      for combo in combinations(words, i):
        combos.append(combo)

The combinations that contain all the words in the query are given the 'AND' match-type which will appear first in the results and then every other combination will be classified as the 'OR' match-type and be displayed after. Each combination will be passed as an input to another function 'matching(word_list)' where word_list is a given combination. The function will read through each word in the input and search the database for the corresponding states, universities or degrees and then add all of its corresponding results and information into a list that contains the information of all the combinations within the search query. In the end, that list containing all of the results is returned in json form.  