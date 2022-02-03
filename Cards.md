Cards contain questions and answers.

GET Requests:
- JSON format requires the format {"card": _card_number_}

card_number is an integer.

A JSON object will be returned in the format:
{
   "question": question,
   "answer1": answer1,
   "answer2": answer2,
   "answer3": answer3,
   "answer4": answer4,
   "correct_answer": correct_answer,
   "user_id": user_id
}

question: a String indicating the question to be asked
answer1, answer2, answer3, answer4: Strings indicating the possible answers to the question
correct_answer: an Integer corresponding to the correct answer
user_id: an Integer identifier indicating the user who created the card