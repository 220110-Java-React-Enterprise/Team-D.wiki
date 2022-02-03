Cards are the representation of a flash card - basically, a question followed by four possible answers.  These can be retrieved by the following methods:

# GET Requests:  
## 1. Submitting Key-value pairs
A get request can be submitted in text/plain with key-value pairs.

**Parameters:**  
card_id: An integer identifying the card's unique identification number.

**Return:**  
Returns a JSON object (see below).

**Example:**  
http://some-fake-url.net/Flashcard/card?card_id=2


## 2. Submitting in JSON format  
Get requests can be made by sending a JSON object in this format: 
```
{
    "card_id": card_id
}  
```

**Parameters:**
- card_id is an integer, the unique ID of that card.

**Return:**
A JSON object will be returned in the format:  
```
{  
    "question": question,
    "answer1": answer1,
    "answer2": answer2,  
    "answer3": answer3, 
    "answer4": answer4,  
    "correct_answer": correct_answer,  
    "creator_id": creator_id  
}
```

**Parameters:**  
- question: a string indicating the question to be asked.  
- answer1, answer2, answer3, answer4: strings indicating the possible answers to the question.  
- correct_answer: an integer corresponding to the correct answer.  
- creator_id: an integer identifier indicating the user who created the card.  

**Example:**  
```
{
    "card_id": 3,
    "question": "What is an ORM?",
    "answer1": "Ordinary Relational Map",
    "answer2": "Object-Relational Mapping",
    "answer3": "Object-Rotational Mapping",
    "answer4": "Objective Relation Map",
    "correct_answer": null,
    "creator_id": 3
}
```