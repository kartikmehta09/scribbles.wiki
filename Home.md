Welcome to the scribbles wiki!
Scala 

select columns from dataframe

https://stackoverflow.com/questions/43553803/spark-dataframe-select-based-on-column-index

val colNames = Seq("col1", "col2" ...... "col99", "col100")

val selectColNames = Seq("col1", "col3", .... selected column names ... )

val selectCols = selectColNames.map(name => df.col(name))

df = df.select(selectCols:_*)
/////
val df = Seq((1, 2, 3 ,4, 5, 6)).toDF

val colNos = Seq(0, 3, 5)

df.select(colNos map df.columns map col: _*).explain
/////

Maven Respository
https://mvnrepository.com/artifact/org.apache.spark/spark-mllib


Zip Index 

https://alvinalexander.com/scala/scala-zip-zipwithindex-stream-examples
https://alvinalexander.com/scala/passing-function-to-function-argument-anonymous
https://alvinalexander.com/scala/how-to-use-zipwithindex-create-for-loop-counters-scala-cookbook
http://allaboutscala.com/tutorials/chapter-8-beginner-tutorial-using-scala-collection-functions/scala-zipwithindex-example/
https://stdatalabs.com/2016/09/assigning-row-number-in-spark-using/

https://stackoverflow.com/questions/2213323/how-can-i-use-map-and-receive-an-index-as-well-in-scala
http://daily-scala.blogspot.com/2010/05/zipwithindex.html
https://coderanch.com/t/670122/languages/Add-element-List-Array
https://stackoverflow.com/questions/43587835/map-column-values-to-a-a-numeric-type-in-spark
val myList = List("a", "b", "c")

myList.zipWithIndex.map { case (element, index) => 
   println(element, index) 
   s"${element}(${index})"
}

Appending
https://stackoverflow.com/questions/7794063/appending-an-element-to-the-end-of-a-list-in-scala
https://stackoverflow.com/questions/7794063/appending-an-element-to-the-end-of-a-list-in-scala
https://alvinalexander.com/scala/how-add-elements-to-a-list-in-scala-listbuffer-immutable
https://alvinalexander.com/scala/how-to-create-range-list-seq-array-numbers-in-scala
https://stackoverflow.com/questions/43406887/spark-dataframe-how-to-add-a-index-column-aka-distributed-data-index
https://www.programcreek.com/scala/org.apache.spark.sql.Row


Persist on 
https://docs.microsoft.com/en-us/sql/big-data-cluster/train-and-create-machinelearning-models-with-spark?view=sqlallproducts-allversions

https://dataplatform.cloud.ibm.com/analytics/notebooks/c8652d2c-bfc9-4354-8168-f1c9f7f8dfc2/view?access_token=02a83fea8450a452c8de76af98dae078459d0f56810ddef4f4c62d5bc4fc72cf

https://medium.com/ibm-watson-data-lab/keeping-your-machine-learning-models-up-to-date-f1ead546591b

https://github.com/IBM/predictive-model-on-watson-ml/issues/3

https://docs.microsoft.com/en-us/azure/lab-services/devtest-lab-troubleshoot-artifact-failure

https://cdn2.hubspot.net/hubfs/438089/notebooks/spark2.0/ML%20persistence%20in%202.0.html

https://databricks.com/blog/2016/05/31/apache-spark-2-0-preview-machine-learning-model-persistence.html

https://jaceklaskowski.gitbooks.io/mastering-apache-spark/spark-mllib/spark-mllib-pipelines-persistence.html


Parquet
https://spark.apache.org/docs/latest/sql-data-sources-parquet.html

Multi Armed Bandit
https://towardsdatascience.com/solving-the-multi-armed-bandit-problem-b72de40db97c
https://towardsdatascience.com/brief-introduction-to-markov-chains-2c8cab9c98ab

Clustering
https://towardsdatascience.com/an-introduction-to-clustering-algorithms-in-python-123438574097
https://hdbscan.readthedocs.io/en/latest/comparing_clustering_algorithms.html
https://www.kaggle.com/dhanyajothimani/basic-visualization-and-clustering-in-python
https://stackabuse.com/hierarchical-clustering-with-python-and-scikit-learn/
https://www.datacamp.com/community/tutorials/k-means-clustering-python





List("a(0)", "b(1)", "c(2)")

/////

val ls = List("a","b","c")
val ls_index_map = ls.zipWithIndex.toMap

List Index
https://stackoverflow.com/questions/17873698/finding-the-index-of-an-element-in-a-list-scala/17873722
https://www.dotnetperls.com/indexof-scala
https://stackoverflow.com/questions/43406887/spark-dataframe-how-to-add-a-index-column-aka-distributed-data-index
https://hadoopist.wordpress.com/2016/05/24/generate-unique-ids-for-each-rows-in-a-spark-dataframe/
https://stackoverflow.com/questions/4981689/get-item-in-the-list-in-scala


IsIn
https://ksn06.wordpress.com/2016/09/28/learning-spark-applying-filter-using-isin-method/

Sql Case
https://stackoverflow.com/questions/25157451/spark-sql-case-when-then


Window index (Python)
https://stackoverflow.com/questions/38875599/add-index-column-to-existing-sparks-dataframe/42025500

Index lookup
https://blogs.msdn.microsoft.com/azuredatalake/2016/06/09/appending-an-index-column-to-distributed-dataframe-based-on-another-column-with-non-unique-entries/

Filter
http://sqlandhadoop.com/spark-dataframe-like-not-like-rlike/  http://sqlandhadoop.com/spark-dataframe-like-not-like-rlike/ 
http://allaboutscala.com/big-data/spark/
https://alvinalexander.com/scala/how-to-use-filter-method-scala-collections-cookbook
https://stackoverflow.com/questions/35759099/filter-spark-dataframe-on-string-contains
https://stackoverflow.com/questions/41889974/filter-df-when-values-matches-part-of-a-string-in-pyspark/41890264
https://spark.apache.org/docs/2.3.0/api/sql/#like
https://stackoverflow.com/questions/35759099/filter-spark-dataframe-on-string-contains


Spark
https://mapr.com/blog/using-apache-spark-dataframes-processing-tabular-data/
https://jaceklaskowski.gitbooks.io/mastering-spark-sql/spark-sql-Column.html
https://spark.apache.org/docs/2.2.0/sql-programming-guide.html
https://spark.apache.org/docs/1.6.3/api/java/org/apache/spark/sql/Column.html
http://xinhstechblog.blogspot.com/2016/05/overview-of-spark-dataframe-api.html


Collections
https://docs.scala-lang.org/overviews/collections/seqs.html
https://www.scala-lang.org/api/2.7.0/scala/collection/mutable/ListBuffer.html
https://www.tutorialspoint.com/scala/scala_arrays.htm
https://stackoverflow.com/questions/674639/scala-best-way-of-turning-a-collection-into-a-map-by-key
https://stackoverflow.com/questions/674639/scala-best-way-of-turning-a-collection-into-a-map-by-key
https://stackoverflow.com/questions/25268493/scala-turn-list-of-strings-to-a-key-value-map
https://stackoverflow.com/questions/49298290/how-to-call-a-function-which-returns-an-int-in-scala-data-frame-and-append-it


///////
Map Flatmap 
http://www.brunton-spall.co.uk/post/2011/12/02/map-map-and-flatmap-in-scala/
https://www.credera.com/blog/technology-insights/mastering-scala-understanding-map-and-flatmap/
http://www.brunton-spall.co.uk/post/2011/12/02/map-map-and-flatmap-in-scala/
http://allaboutscala.com/tutorials/chapter-8-beginner-tutorial-using-scala-collection-functions/scala-map-example/
https://alvinalexander.com/scala/fp-book/how-to-write-scala-map-function
https://alvinalexander.com/scala/how-to-transform-collections-map-method-anonymous-functions-scala


Renaming columns in scala
https://stackoverflow.com/questions/35592917/renaming-column-names-of-a-dataframe-in-spark-scala
https://medium.com/@mrpowers/performing-operations-on-multiple-columns-in-a-spark-dataframe-with-foldleft-42133f82de04
https://sktechie.wordpress.com/2018/04/30/how-to-rename-multiple-columns-of-dataframe-in-spark-scala/

List sorted
https://www.dotnetperls.com/sorted-scala
https://stackoverflow.com/questions/30332619/how-to-sort-by-column-in-descending-order-in-spark-sql
https://alvinalexander.com/scala/how-to-sort-map-in-scala-key-value-sortby-sortwith
https://stackoverflow.com/questions/7802851/whats-the-best-way-to-inverse-sort-in-scala
https://blog.knoldus.com/sorting-in-scala-using-sortedsortby-and-sortwith-function/
https://blog.knoldus.com/sorting-in-scala-using-sortedsortby-and-sortwith-function/
https://stackoverflow.com/questions/30332619/how-to-sort-by-column-in-descending-order-in-spark-sql/32052881
https://alvinalexander.com/scala/how-to-sort-map-in-scala-key-value-sortby-sortwith

List endsWith
https://stackoverflow.com/questions/41803989/scala-filter-dataframe-using-endswith
https://stackoverflow.com/questions/41803989/scala-filter-dataframe-using-endswith
https://www.guru99.com/string-endswith-method-java.html
https://alvinalexander.com/scala/seq-class-methods-examples-syntax
https://intellipaat.com/tutorial/scala-tutorial/scala-strings/
https://stackoverflow.com/questions/45986697/using-saved-spark-model-to-evaluate-new-data


Substring
https://www.edureka.co/community/2677/use-length-function-in-substring-in-spark
https://stackoverflow.com/questions/47603836/scala-spark-filter-rows-in-dataframe-with-substring-and-character

reinforcement 
https://www.cs.helsinki.fi/u/wikla/OTS/Sisalto/examples/html/ch23.html


Pattern Matching https://www.protechtraining.com/blog/post/an-introduction-to-pattern-matching-in-scala-842
https://www.journaldev.com/8079/scala-tuples-and-maps-example
https://www.journaldev.com/scala

functions https://www.journaldev.com/7713/scala-functions-declaration-definition-invocation-and-nested-functions
https://www.journaldev.com/7751/scala-closures-free-and-bound-variables-anonymous-functions
Slice https://www.journaldev.com/11113/scala-slice-function
https://www.journaldev.com/12122/scala-caseclass-caseobject-part2
https://www.journaldev.com/9733/scala-caseclass-caseobject-part1
https://www.journaldev.com/7497/scala-classes-objects-singleton-objects-companion-classes
https://www.journaldev.com/7915/scala-arrays-example
https://www.journaldev.com/7905/scala-loop-control-statements-while-do-while-for-loops
https://www.journaldev.com/7905/scala-loop-control-statements-while-do-while-for-loops
https://www.journaldev.com/7905/scala-loop-control-statements-while-do-while-for-loops
https://www.journaldev.com/7898/scala-if-else-statement-example-tutorial
https://www.journaldev.com/7830/scala-pattern-matching-with-case-statement
https://www.journaldev.com/7830/scala-pattern-matching-with-case-statement
https://www.journaldev.com/7751/scala-closures-free-and-bound-variables-anonymous-functions
https://www.journaldev.com/scala


List map
scala map https://stackoverflow.com/questions/6823588/how-to-create-an-lookup-map-in-scala
https://stackoverflow.com/questions/36562678/sparks-column-isin-function-does-not-take-list?noredirect=1&lq=1
http://allaboutscala.com/tutorials/chapter-6-beginner-tutorial-using-scala-immutable-collection/scala-tutorial-learn-use-immutable-map/
http://allaboutscala.com/tutorials/chapter-6-beginner-tutorial-using-scala-immutable-collection/scala-tutorial-learn-use-immutable-map/
https://stackoverflow.com/questions/8016750/convert-list-of-tuple-to-map-and-deal-with-duplicate-key
https://stackoverflow.com/questions/49362235/scala-how-to-initialize-a-map-of-maps-in-scala

https://stackoverflow.com/questions/674639/scala-best-way-of-turning-a-collection-into-a-map-by-key
http://uclmr.github.io/stat-nlp-book-scala/05_tutorial/02_intro_to_scala_part2.html


https://stackoverflow.com/questions/6823588/how-to-create-an-lookup-map-in-scala

case https://stackoverflow.com/questions/37064315/how-to-write-case-with-when-condition-in-spark-sql-using-scala/37108127

https://www.edureka.co/community/6098/filtering-spark-dataframe-based-matching-values-from-list

List https://stackoverflow.com/questions/18933405/print-first-element-in-list-using-scala
https://stackoverflow.com/questions/33981487/filter-spark-dataframe-by-checking-if-value-is-in-a-list-with-other-criteria
https://stackoverflow.com/questions/18933405/print-first-element-in-list-using-scala
https://stackoverflow.com/questions/7571635/fastest-way-to-check-if-a-value-exist-in-a-list
https://stackoverflow.com/questions/33981487/filter-spark-dataframe-by-checking-if-value-is-in-a-list-with-other-criteria

functions
http://allaboutscala.com/tutorials/chapter-8-beginner-tutorial-using-scala-collection-functions/scala-exists-function/

Collections
http://allaboutscala.com/tutorials/chapter-7-beginner-tutorial-using-scala-mutable-collection/scala-tutorial-learn-use-mutable-map/

isin 
http://sqlandhadoop.com/spark-dataframe-in-not-in/
https://stackoverflow.com/questions/32551919/how-to-use-column-isin-with-list 
https://stackoverflow.com/questions/40692025/how-to-update-column-based-on-a-condition-a-value-in-a-group
https://stackoverflow.com/questions/40692025/how-to-update-column-based-on-a-condition-a-value-in-a-group

https://www.dotnetperls.com/list-scala

http://joelabrahamsson.com/learning-scala-part-four-classes-and-constructors/
http://joelabrahamsson.com/learning-scala-part-two-installation-and-tools/

http://fileadmin.cs.lth.se/scala/scala-impatient.pdf

https://www.dotnetperls.com/list-scala

http://uclmr.github.io/stat-nlp-book-scala/05_tutorial/02_intro_to_scala_part2.html

https://alvinalexander.com/scala/how-to-use-scala-match-expression-like-switch-case-statement

https://alvinalexander.com/scala/iterating-scala-lists-foreach-for-comprehension

https://alvinalexander.com/scala/how-to-access-map-values-getorelse-scala-cookbook

https://alvinalexander.com/scala/scala-maps-map-class-examples

https://alvinalexander.com/scala/how-to-access-map-values-getorelse-scala-cookbook

https://alvinalexander.com/scala/how-to-use-pattern-matching-scala-match-case-expressions

https://alvinalexander.com/scala/create-iterating-scala-string-maps

https://alvinalexander.com/scala/scala-maps-map-class-examples

https://alvinalexander.com/scala/scala-if-then-ternary-operator-cookbook-examples

https://alvinalexander.com/scala/how-to-add-update-remove-elements-immutable-maps-scala

https://alvinalexander.com/scala/how-to-create-maps-class-examples-scala-cookbook

https://alvinalexander.com/scala/how-to-use-if-then-expressions-guards-in-case-statements-scala

https://alvinalexander.com/scala/scala-control-structures-examples-if-then-match-case-for

https://alvinalexander.com/scala/create-iterating-scala-string-maps

https://alvinalexander.com/scala/scala-if-then-else-syntax-returning-value-functional-programming

https://alvinalexander.com/scala/how-to-extract-unique-elements-scala-sequences-cookbook

https://alvinalexander.com/scala/how-to-get-map-class-keys-values-iterators-scala-cookbook 

https://alvinalexander.com/scala/scala-class-examples-constructors-case-classes-parameters 

https://alvinalexander.com/scala/how-to-create-multiple-class-constructors-in-scala-alternate-constructors 

https://alvinalexander.com/scala/functional-programming-simplified-book 


ML 

https://stackoverflow.com/questions/32277576/how-to-handle-categorical-features-with-spark-ml

https://databricks-prod-cloudfront.cloud.databricks.com/public/4027ec902e239c93eaaa8714f173bcfc/1221303294178191/2620145786109408/6190062569763605/latest.html

https://towardsdatascience.com/choosing-the-right-encoding-method-label-vs-onehot-encoder-a4434493149b

https://towardsdatascience.com/feature-encoding-with-spark-2-3-0-part-1-9ede45562740
https://towardsdatascience.com/@roshinijohri
https://towardsdatascience.com/feature-encoding-made-simple-with-spark-2-3-0-part-2-5bfc869a809a
https://towardsdatascience.com/feature-encoding-made-simple-with-spark-2-3-0-part-2-5bfc869a809a

/////////
fasttext

https://www.kaggle.com/vsmolyakov/keras-cnn-with-fasttext-embeddings

https://www.kaggle.com/nzw0301/simple-keras-fasttext-val-loss-0-31

fasttext imdb https://github.com/keras-team/keras/blob/master/examples/imdb_fasttext.py

https://keras.io/examples/imdb_fasttext/ . https://blog.keras.io/using-pre-trained-word-embeddings-in-a-keras-model.html 

https://blog.manash.me/how-to-use-pre-trained-word-vectors-from-facebooks-fasttext-a71e6d55f27

https://martinbel.github.io/fast-text.html

https://www.analyticsvidhya.com/blog/2018/01/online-learning-guide-text-classification-vowpal-wabbit-vw/

Online Learning with Text Classification using Vowpal Wabbit

Online Learning Vs Batch Learning

Online learning is a method of machine learning that stores and processes only one training example at a time sequentially. It assumes an initial predictive model and updates its parameters for future predictions at each step. Other algorithms based on batch learning perform training on the whole batch.
Batch learning requires the whole batch to be stored in the memory and once we have some new training data, the model has to retrain on the entire set again.  Since online learning processes only one training example at a time, its storage requirements are met even by an average system that is able to fit at least one training example in memory.
In online learning, we update our parameters by adding (minus sign) the gradient computed on a single instance of the dataset. Since it’s based on one random data point, it’s very noisy and may go off in a direction far from the batch gradient. Batch learning updates are based on a batch of training examples and hence intermediate updates are much more stable.
Let’s say we want to build a model that identifies spam emails. One way is to download a large corpus of emails, train a model on it and subsequently test it on unseen examples. This is called offline learning. Another way is to take in each email sequentially and continuously update the parameters in a classifier. You guessed it – this is online learning.

https://www.analyticsvidhya.com/blog/2018/01/online-learning-guide-text-classification-vowpal-wabbit-vw/

Going back to our example of spam classification, imagine a situation where the spammers have found a work-around and started bypassing the existing spam classifier. Two teams have been tasked to solve the problem – The Batch Learning Team and the Online Learning team.

This scenario will be a nightmare for the Batch Learning Team. They will first have to label the new spam emails as spam. Following that, they will retrain the model on the entire dataset to get the new model and then deploy it in production.
The Online Learning Team will still have to label the new spam, but they can do away with retraining the model on the whole dataset. Instead, they can feed the stream of freshly labelled data to an already existing online learning model. They can sit back as it updates the existing model and learns new parameters from each new sample sequentially.

Vowpal Wabbit – A Framework for Online Learning
SkLearn has SGDClassifier and SGDRegressor from sklearn.linear_model. These are nice implementations of SGD/online learning but we’ll focus on Vowpal Wabbit as it’s superior to sklearn’s SGD models in many aspects, including computational performance. The Vowpal Wabbit (VW) project is a fast online learning framework sponsored by Microsoft Research and (previously) Yahoo! Research.

When it comes to categorical variables, label encoding or one hot encoding are popular methods of dealing with it. These are good, if we are able to store and process the whole dataset. But online learning does not have the liberty of looking at the complete dataset. Also, real data can be volatile and we cannot guarantee that new values of categorical features will not be added at some point. This issue hampers the use of the trained model when some new data is introduced,

This is where Vowpal Wabbit comes into the picture.

The idea is very simple: convert data into a vector of features. When this is done using hashing, we call the method “feature hashing” or “the hashing trick”.


ROS

ROS package structure http://www.artificialhumancompanions.com/structure-python-based-ros-package/

https://atadiat.com/ar/programming-robot-operating-system-introduction/

https://husarion.com/tutorials/ros-tutorials/1-ros-introduction/
http://www2.ece.ohio-state.edu/~zhang/RoboticsClass/docs/ECE5463_ROSTutorialLecture1.pdf

https://atadiat.com/ar/programming-robot-operating-system-introduction/

http://www.theconstructsim.com/construct-learn-develop-robots-using-ros/robotigniteacademy_learnros/?utm_source=wiki.ros&utm_medium=tutorials&utm_campaign=ignite_wp_page
http://wiki.ros.org/rospy_tutorials/Tutorials

http://wiki.ros.org/melodic/Installation/Debian

Catkin http://docs.ros.org/melodic/api/catkin/html/howto/format2/installing_python.html 

class http://www.theconstructsim.com/ros-developers-live-class-develop-with-ros/?utm_source=wiki.ros&utm_medium=tutorials&utm_campaign=live_class_page 
http://www.theconstructsim.com/ros-developers-live-class-develop-with-ros/?utm_source=wiki.ros&utm_medium=tutorials&utm_campaign=live_class_page

http://www.theconstructsim.com/construct-learn-develop-robots-using-ros/robotigniteacademy_learnros/ros-courses-library/using-openai-with-ros-online-course/

http://www.theconstructsim.com/construct-learn-develop-robots-using-ros/robotigniteacademy_learnros/ros-courses-library/ros-courses-ros-navigation-in-5-days/

http://www.theconstructsim.com/construct-learn-develop-robots-using-ros/robotigniteacademy_learnros/ros-courses-library/robot-creation-with-urdf/

http://www.theconstructsim.com/construct-learn-develop-robots-using-ros/robotigniteacademy_learnros/ros-courses-library/robot-creation-building-and-rosifying-a-robot-from-scratch/

http://www.theconstructsim.com/construct-learn-develop-robots-using-ros/robotigniteacademy_learnros/ros-courses-library/ros-python-course/

http://www.theconstructsim.com/construct-learn-develop-robots-using-ros/robotigniteacademy_learnros/ros-courses-library/robot-ai-deep-learning-domain-randomization/

http://www.theconstructsim.com/construct-learn-develop-robots-using-ros/robotigniteacademy_learnros/ros-courses-library/ros-deep-learning-with-tensor-flow-101-python/

http://www.theconstructsim.com/construct-learn-develop-robots-using-ros/robotigniteacademy_learnros/ros-courses-library/using-openai-with-ros-online-course/

TF http://wiki.ros.org/tf/Tutorials
http://wiki.ros.org/tf/Tutorials/Introduction%20to%20tf
http://wiki.ros.org/tf/Tutorials

http://wiki.ros.org/stage/Tutorials

http://wiki.ros.org/dynamixel_controllers/Tutorials
http://wiki.ros.org/Industrial/Tutorials
http://wiki.ros.org/navigation/Tutorials/RobotSetup/TF
http://wiki.ros.org/navigation/Tutorials

http://wiki.ros.org/nodelet/Tutorials

http://wiki.ros.org/kobuki/Tutorials/Write%20your%20own%20controller%20for%20Kobuki
http://wiki.ros.org/actionlib_tutorials/Tutorials
http://wiki.ros.org/visualization/Tutorials
http://wiki.ros.org/ROS/Tutorials/

https://www.allaboutcircuits.com/technical-articles/an-introduction-to-robot-operating-system-ros/


RF 
https://github.com/mkhattab/hackerrank-solutions/blob/master/track-1/bot-saves-princess.org

https://machinelearning-python.blogspot.com/2017/08/hackerrank-artificial-intelligence-bot.html

https://www.geeksforgeeks.org/position-of-robot-after-given-movements/
https://www.geeksforgeeks.org/minimum-steps-to-reach-a-destination/
https://www.geeksforgeeks.org/minimum-positive-points-to-reach-destination/
https://www.hackerrank.com/challenges/saveprincess . https://www.hackerrank.com/challenges/saveprincess
https://github.com/mkhattab/hackerrank-solutions/blob/master/track-1/bot-saves-princess.org


2nd https://github.com/mkhattab/hackerrank-solutions/blob/master/track-1/bot-saves-princess-2.org 
https://github.com/HugApps/hackerrank-solutions/blob/master/Bot%20Saves%20Princess2
https://github.com/HugApps/hackerrank-solutions/blob/master/Bot%20Saves%20Princess2
https://chaitanyabaweja.wordpress.com/2017/02/22/solution-to-hacker-ranks-bot-saves-princess/
https://github.com/mkhattab/hackerrank-solutions/blob/master/track-1/bot-saves-princess.org

https://www.hackerrank.com/challenges/botclean . https://www.hackerrank.com/challenges/botclean

https://github.com/Murillo/Hackerrank-Artificial-Intelligence/blob/master/Bot-Building/botclean.py
https://github.com/jHeavenlyDream/HackerRank/blob/master/src/com/hackerrank/artificalintelligence/botbuilding/BotClean.java
https://techutils.in/blog/2016/02/17/botclean-hackerrank/
http://techutils.in/page/9/
http://fuykgy.blogspot.com/2018/09/botclean-challenge.html

https://codereview.stackexchange.com/questions/131768/hackerrank-bot-saves-princess-2
https://wanderoveryonder.fandom.com/wiki/The_Hero

https://www.hackerrank.com/challenges/click-o-mania
https://gist.github.com/codesections/10466892dd9e232500a7450929c16fac
https://www.coursehero.com/file/p7ndpdq/516-Clickomania-Same-Game-Clickomania-or-Same-Game-BDD-02-is-a-computer-puzzle/
https://wenku.baidu.com/view/16aa76758e9951e79b8927d9.html
https://wenku.baidu.com/view/dd450c22af45b307e8719734.html

Packman
http://massivealgorithms.blogspot.com/2015/01/hackerrank-pacman-dfs.html
https://github.com/TomLous/hackerrank/blob/master/src/main/scala/ai/astar_search/PacManDFS.scala

https://github.com/TomLous/hackerrank/blob/master/src/main/scala/algorithms/warmup/SolveMeFirst.scala
https://www2.cs.duke.edu/courses/spring16/compsci270/hw1/
https://medium.com/@lennyboyatzis/ai-teaching-pacman-to-search-with-depth-first-search-ee57daf889ab
https://medium.com/@lennyboyatzis/ai-teaching-pacman-to-search-with-depth-first-search-ee57daf889ab
https://ipvs.informatik.uni-stuttgart.de/mlr/marc/teaching/Lecture-AI.pdf

https://github.com/dmolony/Backgammon/blob/master/src/com/bytezone/backgammon/Game.java
https://www.gnu.org/software/gnubg/manual/gnubg.html
https://www.chegg.com/homework-help/questions-and-answers/consider-peg-solitaire-game-demonstrated-class-found-online-constrained-grid-presented-loc-q34950662
https://www.gnu.org/software/gnubg/manual/gnubg.html

https://people.rit.edu/nxe4814/105/project2/
http://www.aclweb.org/anthology/W15-5904
https://www.shivarweb.com/11495/how-to-advertise-on-craigslist/
https://nycdatascience.com/blog/student-works/web-scraping/scraping-used-items-on-craigslist-org-with-scrapy/
https://nycdatascience.com/blog/student-works/scraping-craiglist/
https://www.dataquest.io/blog/apartment-finding-slackbot

https://www.hackerrank.com/challenges/document-classification/problem






http://wiki.ros.org/rosserial?distro=kinetic

http://wiki.ros.org/navigation/Tutorials/RobotSetup/TF
http://wiki.ros.org/pcl/Tutorials
https://answers.ros.org/question/283140/how-to-import-python-modules-to-my-node/

University http://www2.ece.ohio-state.edu/~zhang/RoboticsClass/docs/ECE5463_ROSTutorialLecture1.pdf 
