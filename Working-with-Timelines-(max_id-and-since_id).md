Each twiter API request retuns timeline of data. The problem here is the number of tweets the API have. Since there are always new tweets on the job; creating pages for new tweets is a really hard task to complete.

Here is the approach: "max_id parameter":
- Instead of reading new tweets that are posted (which changes freq) id's of the tweets relative to timeline is read.
- Application get a timeline endpoint, which specifys a count
- then while getting subsequent responses; it also holds the lowest_id possible.
- then the lowest_id will be the next max id for subsequent request.
- max_id-1 can be used to prevent showing redundant tweets.

Greatest efficiency: since_id:
- By going backwards is a effiecient way to show tweets; it could generate situations like showing redundant tweets,
- So another parameter could be needed.
- since_id will only allow tweets to be shown if only they are newer from the last process.

