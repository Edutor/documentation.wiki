This is an attempt at locating, evaluating and comparing existing
assignment correction systems. The document starts with the analysis
of the systems which are outlined in a later section.
It is likely that I missed some projects, so please let me know if you are
aware of any shortcomings. It goes without saying that comments and critique
will be received with gratitude.

Author: Jens <jeep@cphbusiness.dk>

# Analysis
With the exception of Web-CAT, all the systems work 

with strictly


delimited problems, narrowed down to one or two functions that
can be evaluated by a similarly constrained test file or suite.

For editing/submission most projects use an editor situated in
the browser, which works quite well when writing one or two
functions. Code Judge uses a file-upload function which seems
clumsy and slow compared to the other commercial solutions. I
failed to install the Web-CAT system after some time, so it is
still unknown how they evaluate their system. However, if one
is to increase the scope of the coding challenges, it will be
necessary to have a more intelligent editor (IDE) with features
like tabs, code-completion etc. This technology has arrived
to the browser with for instance [Atom](https://atom.io/).

All systems use server-side evaluation. For most systems
they evaluate the code within 10-30 seconds, depending on the size
of the task and the number of tests. However especially
Code Wars is unstable and slow and can take several minutes to
complete a test.

Code Wars and Code Eval makes extensive use of gamification. In the
case of Code Eval they openly advertise with companies looking for
candidates. For Code Wars it is more subtle, but I suspect they are
using it as a sort of incubator to some extent. It is unclear to me
whether it is because of the promise to get a job, or if it is from
the sheer efficiency of their gamification system, both Code Eval
and Code Wars have a huge *player base*, and a large number of
contributers to their ecosystem - both in terms of assignments/problems
and documentation/issue tracking.

In extension of this most systems has a degree of user involvement. Code
Judge lets teachers define the code and tests. Code Wars lets user define
tasks that can be rated by other users. The tasks with low rating will
naturally rarely see the light of day. Letting users contribute to the
system further bolsters the community *feeling* and can be integrated
with the gamification element above.

Most systems also keep track of problem difficulty. The ones that do
use a one-dimensional metric. However, for the proprietary systems it
is impossible to know what information they store. It is likely that
they track easily accessible information. Two obvious examples could be
the time it took to solve a problem and the current 'level' of the user
solving the problem.

Of the systems I have evaluated, Coding bat looks to be closest to
our basic requirements. The model is easy to copy (server-side evaluation
of browser code with hidden tests) and extend with features like
points or similar. Apart from this basic system, I will highlight four aspects
I believe are worth looking into.

## Client-side evaluation
One is client-side evaluation.
I cannot help but wonder why all the systems evaluate code server-side,
since almost all modern languages now compiles to JavaScript.
Technically there should be no hindrance to running code
client-side (10-30 seconds for code evaluation is slow for modern standards),
giving the user a much faster experience (feedback loop) and keeping
server- and maintenance costs at a minimum. However, running things
client-side would limit I/O operations (unless mocked out). I have not looked
further into the feasibility of compiling and running code client-side.

## Task ranking
Tobias mentioned this idea during a talk a few days ago.
Having a simple task list like Coding bat is
interesting for teaching specific subjects like arrays, sorting etc.
But for a more general use of the platform, it could be interesting to have
a way to sort tasks into difficulty levels, suited to the individual
student. The immediate gain would be pedagogical and motivational, but
multidimensional metrics could be employed to rank tasks on things like
time, learning outcome or maybe even something as fluffy as fun.

The core idea would be to let the students do the ranking. By rating the
task they just saw. The results could be correlated with the student level
and used to update the task rank in one or more dimensions.

## User involvement
User involvement would mean letting users (teachers or students) contribute
to the content - in this case tasks. This would grow the code base faster
than we would be able to ourselves, and increase the sense of ownership
and adoption.

## Gamification
Involvement can be coupled with gamification. The success seen by Code Wars
and Code Eval shows that turning this into fun makes it much more attractive.
Gamification does not have to be as profound as they do it in Code Wars. By
simply giving the users subtle carrots (*you are now better at X*) and sticks
(*you have been inactive for a week - complete an assignment to keep your
rank*) can be ways to increase usage of the system. However, this depends
heavily on the level of involvement we wish, and will have to be deployed with
utmost care to avoid over-use and potentially derailing the original purpose.

## Preliminary conclusion
Unfortunately for us it does not look like there is any existing infrastructure
we can build upon. I am still waiting for a reply from the author of Coding bat,
but we will most likely have to build something from scratch. It did seem like
Code Wars had some open-source libraries which could be useful if we choose a
similar server-sided model.

On a brighter node this means that there is a niche to be filled. With an
open-source model it might even become a popular project, attracting other
developers and contributors - if it is done right. Regardless, this analysis
shows that there is a plentitude of projects that can inspire us, ultimately
helping us to further the goals of the project.

# Existing systems
I tried to include systems that centers
on code assigments and evaluation of correctness. The projects
I have found are diverse and dispersed. It is only few that
centers on assesing whether a piece of code is correct or not.
Correctness however, is a recurring theme which is why I included
quite a few projects that are strictly only concerned with
*assignments* as a smaller part of a whole.

I listed systems which might be interesting for
perspectives such as evaluation criteria or gamification
properties below this section.

## Coding bat
* Developer: Nick Parlante (private person)
* URL: codingbat.com
* Editor: In browser
* Evaluation: Server-side
* Languages: Java and Python

A site where small tasks are solved and corrected with tests.
contains a large amount of Java problems and a modest amount
of python.

I reached out to the author and are waiting for his reply.

## Web-CAT
* Developer: OSS community
* URL: web-cat.org
* Editor: Local
* Evaluation: Server-side
* Languages: Java

System to install to setup code evaluation for an organisation
or the like. Source-code activity stopped in 2012.
Can integrate with Eclipse.

## Code Judge
* Developer: Private company (previously DTU)
* URL: www.codejudge.net
* Editor: Upload file
* Evaluation: Server-side
* Languages: Java

A proprietary system used at DTU and ITU. Has been proven to
work, but has a slightly clumsy submission interface by file
upload.

The author lives in Copenhagen and are available for sharing
his experiences, knowing that we cannot buy the system.

## Code Wars
* Developer: Qualified
* URL: codewars.com
* Editor: In browser
* Evaluation: Server-side
* Languages: 24 (!)

A coding platform which gamifies coding challenges. Contains
a staggering amount of challenges (kata) curated primarily
by users. Used by Qualified as part of a hiring platform.

The GitHub repository of CodeWars contain some interesting
projects. For instance they have a CLI runner that can
execute unsafe code using testing frameworks within Docker
containers. Licensed under GPL3. https://github.com/Codewars

## Code eval
* Developer: CodeEval Inc
* URL: codeeval.com
* Editor: In browser
* Evaluation: Server-side
* Languages: 18

A system where you can solve coding challenges to increase your
rank. Companies can hire people based on their profiles and give
them challenges to see if they can solve particular challenges.

## Leet code
* Developer: LeetCode
* URL: leetcode.com
* Editor: In browser
* Evalutation: Server-side
* Languages: 11

A system where coders can practice on a number of assignments and
companies can interview candidates by asking them to solve coding
challenges.

# Relevant projects
Projects listed here are not directly associated with assignment
correction, but might be interesting to know about for us.

## Code golf
* URL: code-golf.com

A project that contains tons of smaller examples. 'Code golf' refers
to the recreational activity of solving programming exercises with
minimum lines of code. The smaller the program, the better the solution.

## Rosetta code
* URL: http://rosettacode.org/wiki/Rosetta_Code

Like the rosetta stone, but for programming code. Contains a large
number of coding problems, all solved in a plentitude of languages.
