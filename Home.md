Welcome to the akka-react-cloudant wiki!

When designing computer applications, the programming model needs to consider scalability, resilience, fault tolerant and most importantly high performance. The system should be able to cope with network latency, memory usage, and high computation required by the system. To overcome these situations, Akka's actor model allows you to create actors to cope with the modern computer architectures.
<h1>Akka Actors</h1>
An actor is the smallest unit of your Akka-based application. An Akka is a container for several components. The components include actors state, behavior, mailbox, child actors and Supervisor Strategy. Akka ensures that the communication is through asynchronous messaging and its the only way to interact. This means that you can send a message to an actor and forget about it. When a sender sends a message to an actor, the message ends up in the mailbox, which is dispatched to the actor asynchronously by the dispatcher. Dispatcher's job is to enqueue and dequeue messages from the mailbox and send it to the actor to execute the business logic, one at a time. An actor encapsulates state and behavior. The state and behavior, represent attributes and business logic of the actor. Akka takes care of all the necessary synchronization to make sure the state of any actor is visible to any other actor. Child actors are basically new actors created by an actor to do new subtasks. Fault handling is done transparently by Akka applying different strategies in Akka System.
<h2>Akka Actor Components</h2>
&nbsp;

<img class="aligncenter size-full wp-image-1723" src="http://sanjeevghimire.com/wp-content/uploads/2017/10/actorsystem_anatomy.png" alt="" width="571" height="192" />

&nbsp;
<h1>Akka Example</h1>
In this blog post, we will create a Soccer Dashboard for English Premier League. The dashboard is created by web crawling the https://www.premierleague.com/ website. The example will have three parts:
<ul>
 	<li><strong>Data Collection:</strong> We will be only interested in 3 sections of the site Results, Fixtures, and Team Standings. Out of many links in the web page, we will filter on these 3, scrape that page, create a JSON store it in IBM Cloudant NoSQL database. You can use any NoSQL database.</li>
 	<li><strong>Akka-HTTP REST-API: </strong>We will be creating REST based API which has actors to basically GET the data from Cloudant database and send JSON response to the UI</li>
 	<li><strong>Soccer Dashboard: </strong>This is not the main part of the blog but we will be using ReactJS to create a UI to display dashboard UI. The dashboard will contain 4 pages, Results, Fixtures, Team Table and Dashboard.</li>
</ul>
&nbsp;
<h1>Architecture</h1>
<img class="aligncenter size-full wp-image-1739" src="http://sanjeevghimire.com/wp-content/uploads/2017/10/soccer-epl-architecture.jpg" alt="" width="857" height="297" />

&nbsp;
<h2>Defining Actors</h2>
<img class="aligncenter size-full wp-image-1726" src="http://sanjeevghimire.com/wp-content/uploads/2017/10/actors.jpg" alt="" width="582" height="402" />

&nbsp;

We have identified five actors where <code>CrawlingApp</code> is the main class which creates an <code>akka.actor.ActorSystem</code>. ActorSystem is a container where <code>WebCrawler</code>, <code>CloudantReaderWriter</code>, <code>URLValidator</code> and <code>HTMLParser</code> run. The <code>WebCrawler</code> is a mediator that calls other actors. <code>WebCrawle</code>r creates instances of <code>CloudantReaderWriter</code>, <code>URLValidator</code> and <code>HTMLParser</code>. Below shows the asynchronous communication between the actors:

&nbsp;

<img class="aligncenter size-full wp-image-1727" src="http://sanjeevghimire.com/wp-content/uploads/2017/10/sequenceDiagram.jpg" alt="" width="742" height="302" />

With this messaging flow, the JSON after scraping the web will be stored into the IBM Cloudant database. There will be 3 JSON document stored in the database, results, fixtures, and team standing. The next step is to create REST-ful APIs to serve these as JSON so that the ReactJS front end can consume it.
<h2>Creating Actors</h2>
In Akka an actor is a class that implements a trait<code>Actor</code> and you can mix in<code>ActorLogging</code> which gives you an implicit<code>log</code> object to start logging. And you will be needing to override <code>receive</code>method which returns<code>Receive</code>which is the initial behavior of an actor.
<pre class="">class WebCrawler extends Actor with ActorLogging{
  override def receive: Receive = ???
}</pre>
In order to create these actors first, we need to create<code>ActorSystem</code> which is a singleton object per application.Basically, <code>ActorSystem</code> is a factory method that allows you to get an instance of actors. There is only one ActorSystem per application. You cannot directly create actors using the constructor because it throws an exception and violated the asynchronous principle used in Akka.
<pre class="lang:java decode:true">val system = ActorSystem("Crawler")
val webCrawler = system.actorOf(Props[WebCrawler], "WebCrawler")</pre>
<h2>Tell <code>(!)</code> and Ask <code>(?)</code> Operators in Akka</h2>
After you have created the instance of actor you need to pass messages to the actors to execute the logic. <code>!</code> is used for sending messages asynchronously to the actor. In Akka terminology, <code>!</code> means <code>fire and forget</code> also known as <code>tell</code>. <code>?</code> sends a message asynchronously and returns a <code>Future</code> representing a possible reply. Also known as <code>ask</code>
<h1>REST API using Akka HTTP</h1>
The Akka HTTP modules implement client-side and server-side HTTP stack on top of akka-actor and akka-stream. Akka HTTP can be used to create REST-based API. In this example I have created 3 GET API to return JSON results for fixtures, results, and team standing.
<pre class="lang:default decode:true ">GET /results

GET /fixtures

GET /teamtable</pre>
We have a controller class called<code>SoccerController</code> which exposes 3 GET APIs for the ReactJS application to interact and receive JSON response. Akka HTTP comes in a separate JAR and you can get started by adding following dependencies into your project
<pre class="lang:default decode:true ">val akkaVersion = 2.5.4
"com.typesafe.akka" %% "akka-actor" % akkaVersion,
 "com.typesafe.akka" %% "akka-stream"  % akkaVersion,
 "com.typesafe.akka" %% "akka-http" % akkaHttpVersion,</pre>
The next step is to create DSL routes so that frontend can interact. According to Akka HTTP documentation "The high-level, routing API of Akka HTTP provides a DSL to describe HTTP “routes” and how they should be handled. Each route is composed of one or more level of <code>Directive</code> s that narrows down to handling one specific type of request."

For instance, the route will define a <code>path</code> called <code>"/results"</code> and then narrow it down to the request type <code>GET, POST, PUT, UPDATE, DELETE</code> and then <code>onComplete,</code>which will be sent back a an HTTP OK with the JSON as the response body. Instead of sending just string or default HTML you can also use JSON/XML marshallers to send JSON/XML as a response.
<pre class="lang:java decode:true ">val route: Route =
      path("fixtures") {
        get {
          val fixtureJson:Future[String] = (cloudantReader ? GetDocument(DocumentType.Fixtures)).mapTo[String]
          complete(
            fixtureJson
          )
        }
      } ~
        path("teamtable") {
          get {
            val teamTableJson:Future[String] = (cloudantReader ? GetDocument(DocumentType.TeamTable)).mapTo[String]
            complete(
              teamTableJson
            )
          }
        } ~
        path("results") {
          get {
            val resultsJson:Future[String] = (cloudantReader ? GetDocument(DocumentType.Results)).mapTo[String]
            complete(
              resultsJson
            )
          }
        }</pre>
The <code>Route</code> created using the Route DSL is then “bound” to a port to start serving HTTP requests
<pre class="">val bindingFuture = Http().bindAndHandle(corsHandler(route),
                                         config.getString("http.host"),
                                         config.getInt("http.port"))</pre>
The REST API reads documents from IBM Cloudant database and returns you the result to create UI. The ReactJS tutorial is not part of this blog so I will only show you output results in the UI. The source code is available on GitHub.
<h1>Deploying to Cloud Foundry</h1>
In order to deploy to Cloud Foundry, make sure you have an IBM Bluemix account. And you have to install the following to get started.
<ul>
 	<li>Install Cloud  Foundry CLI https://github.com/cloudfoundry/cli</li>
 	<li>Login to CF using: <code>cf login --sso</code> and use one-time password from a given URL to login</li>
 	<li>Create a fat jar using: <code>sbt assembly</code> after going to directory: /akka-epl</li>
 	<li>You need to have <code>manifest.yml</code> file as in the code repository to push it to the cloud foundry app</li>
 	<li>You can push the app using command: <code>cf push</code></li>
 	<li>For Debugging you can see the logs to make sure your app is successfully pushed or not using <code>cf logs akka-react-cloudant --recent</code></li>
 	<li>you can also ssh to the application machine using command: <code>cf enable-ssh &lt;app_name&gt;</code> and  <code>cf ssh &lt;app_name&gt;</code></li>
</ul>
&nbsp;
<h1>OUTPUT</h1>
The components are hosted in IBM Cloudfoundry as apps and the data are stored in IBM cloudant database.

<img class="aligncenter size-large wp-image-1735" src="http://sanjeevghimire.com/wp-content/uploads/2017/10/dashboard-1030x413.png" alt="" width="849" height="340" />

&nbsp;

<img class="aligncenter size-large wp-image-1731" src="http://sanjeevghimire.com/wp-content/uploads/2017/10/teamstanding-1030x483.png" alt="" width="849" height="398" />

&nbsp;

<img class="aligncenter size-large wp-image-1733" src="http://sanjeevghimire.com/wp-content/uploads/2017/10/fixtures-1030x457.png" alt="" width="849" height="377" />

&nbsp;

<img class="aligncenter size-large wp-image-1732" src="http://sanjeevghimire.com/wp-content/uploads/2017/10/results-1030x488.png" alt="" width="849" height="402" />
<h1>GitHub</h1>
The GitHub source links can be found <a href="https://github.com/sanjeevghimire/akka-react-cloudant">here</a>. It contains 3 components.
<ul>
 	<li><strong>Web Crawler for data collection to IBM Cloudant database</strong></li>
 	<li><strong>Akka HTTP REST based API using Routes DSL</strong></li>
 	<li><strong>ReactJS Frontend</strong></li>
</ul>
<h1>Reference Links</h1>
<ul>
 	<li><a href="https://doc.akka.io/docs/akka/current/scala/guide/introduction.html">Introduction to Akka</a></li>
 	<li><a href="https://doc.akka.io/docs/akka-http/current/scala/http/introduction.html">Introduction to Akka HTTP</a></li>
 	<li><a href="https://reactjs.org/">ReactJS</a></li>
 	<li><a href="https://github.com/cloudfoundry/cli">Cloud Foundry CLI</a></li>
 	<li><a href="https://docs.cloudfoundry.org/deploying/index.html">Deploying to Cloud Foundry</a></li>
</ul>