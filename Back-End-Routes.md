# API Endpoints

## Users

<ul>
<li>GET api/users</li>
<ul>
<li>Get a list of all users</li>
</ul>
<li>GET api/users/:userId</li>
<ul>
<li>Get a user based on the userId</li>
</ul>
<li>POST api/users</li>
<ul>
<li>Sign a user up for a new account</li>
</ul>
</ul>

## Questions

<ul>
<li>GET api/questions</li>
<ul>
<li>Get a list of all questions</li>
</ul>
<li>GET api/questions/:questionId</li>
<ul>
<li>Get a question based on the questionId</li>
</ul>
<li>POST api/questions</li>
<ul>
<li>Post a new question to the list of questions</li>
</ul>
</ul>

## Answers

<ul>
<li>GET api/answers</li>
<ul>
<li>Get a list of all answers</li>
</ul>
<li>GET api/answers/:answerId</li>
<ul>
<li>Get an answer based on the answerId</li>
</ul>
<li>POST api/answers</li>
<ul>
<li>Post a new answer to the list of answers</li>
</ul>
</ul>

## Votes

<ul>
<li>GET api/votes</li>
<ul>
<li>Get a list of all votes</li>
</ul>
<li>GET api/votes/:voteId</li>
<ul>
<li>Get a vote based on the voteId</li>
</ul>
<li>POST api/votes</li>
<ul>
<li>Add a vote to the list of votes, and also change the score on whatever question/answer the vote is linked to</li>
</ul>
</ul>