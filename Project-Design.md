![](https://i.imgur.com/QkrexSm.png)

<p>
After reading the problem set and analyzing the different aspects of our system we could draw the class diagram above.<br>
Classes : 
<ul>
	<li>User : class that represent different users (owners, tenants and admins) and we differentiate between them using the role attribute. other attributes are connexion informations and personal information. valid is a boolean to tell if an admin has approved a user or not</li>
	<li>Property : class that will contain informations about the property (price, location , available or not , valid or not...) the available attribute becomes false if the property is rented. valid attribute becomes true when an admin validates a property.</li>
	<li>Attachment: is any document that we attach with property , it may be an image , video or pdf.</li>
	<li>Review : represents what a customer thinks of a property and it is always attached with a rate (a point between 0 and 5)</li>
	<li>Rate : a point between 0 and 5 that how a customer is satified of a service.</li>
	<li>Role: an enumeration to represent the 3 roles of our model (owner, admin , customer)</li>
</ul>
Relations between classes : 
<ul>
	<li>User and Property : there is 3 different relations depending on the role of user : 
		<ol>
			<li>if user is owner : so it's an aggregation, an owner can create 0 or more properties</li>
			<li>if user is customer : so it's a one to many relationship, an customer can rent 0 or more properties</li>
			<li>if user is admin : so it's a one to many relationship, an admin can validate 0 or more properties created by owners</li>
		</ol>
	</li>
	<li>User and User : this relationship is when a user is an admin and can validate 0 or more users (owners, customers and admins). It's a one to many relationship</li>
	<li>Property and attachment: every property can have or not some attachment, so it's aone to many relationship</li>
	<li>Property and Review : A property can be reviewed by costumers , so we have a one to many relationship between a property and review</li>
	<li>Review and Rate : when customer posts a review , he must give one and only one rate, so a one-to-one relationship is between rate and review</li>
	<li>Review and User : when user is a customer , he can give reviews to any property , so one-to-many relationship between user and review</li>

</ul>
</p>
</BODY>
</HTML>