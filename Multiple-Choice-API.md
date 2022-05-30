Multiple Choice is a One-to-One mapping with the Questions Table.   
### Question Entity   
The Question Entity is going to hold a multiple choice object with:   
```
@OneToOne(fetch=FetchType.LAZY, cascade=CascadeType.ALL, mappedBy="question", required=false)
@JsonManagedReference
private MultipleChoice mult_choice; 
```
What the annotation does here, is makes sure that Spring knows that Question is not in charge of the multiple choice data here, and that the data cascades down to the proper object. Since mult_choice may not always be present, we mark it as false (it could be a short_ans instead).    

### Multiple Choice Entity
The Multiple Choice Entity has to have a corresponding One-to-One annotation
```
@OneToOne(cascade = CascadeType.ALL)
@JoinColumn(name= "question_id", nullable = false)
@JsonBackReference
private Question question;
```

### Question Service
To make the calls work, we have to implement the business logic in the Question Service (all business logic should go in services not Controllers).    
The method for POST multiple choice:
```
public Question createNewQuestion(Question question){
        if(question.getQuestion_type().equals("mult_choice")){
            return createNewMultipleChoice(question); 
        }
        else {
            return question; 
        }
    }

public Question createNewMultipleChoice(Question question){
        MultipleChoice multChoice = question.getMult_choice(); 
        multChoice.setQuestion(question); 
        return questionRepository.save(question);
}
```
In order for this to work, we have to pull multChoice from the request body, and then set the question object in the MultipleChoice object. Then you just save the request body to the question and the Cascade makes sure that the multiple choice is also updated.   
The request body should look like: 
```
{
    "mult_choice": {
        "correct_ans": "test",
        "opt_1": "opt1",
        "opt_2": "opt2",
        "opt_3": "opt3",
        "explanation": "explanation"
    },
    "question_type": "mult_choice",
    "question": "question",
    "question_category": "questionCategory",
    "question_class": "questionClass"
}
```  
PUT works the same way, you just have to get the Question first, and the update the values before saving:      
```
public Question updateQuestion(Long questionId, Question newQuestionDetails)
        throws ResourceNotFoundException{
        Question question = questionRepository.findById(questionId)
        .map( q -> {
            if(q.getQuestion_type().equals("mult_choice")){
                return updateMultipleChoice(q, newQuestionDetails);
            } 
            else {
                //will be changed in future with short ans
                return q; 
            }
        })
        .orElseThrow(
            () -> new ResourceNotFoundException("Question not found on :: " + questionId)
        ); 

        return question; 
    }

    public Question updateMultipleChoice(Question question, Question newQuestionDetails){
        //update question
        question.setQuestion(newQuestionDetails.getQuestion()); 
        question.setQuestion_category(newQuestionDetails.getQuestion_category()); 
        question.setQuestion_class(newQuestionDetails.getQuestion_class()); 
        question.setQuestion_type(newQuestionDetails.getQuestion_type()); 

        MultipleChoice multChoice = question.getMult_choice(); 
        multChoice.setQuestion(question);
        multChoice.setCorrect_ans(newQuestionDetails.getMult_choice().getCorrect_ans()); 
        multChoice.setExplanation(newQuestionDetails.getMult_choice().getExplanation());
        multChoice.setOpt_1(newQuestionDetails.getMult_choice().getOpt_1()); 
        multChoice.setOpt_2(newQuestionDetails.getMult_choice().getOpt_2()); 
        multChoice.setOpt_3(newQuestionDetails.getMult_choice().getOpt_3()); 

        return questionRepository.save(question); 
    }
```