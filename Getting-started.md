You can get started with Simplity in various ways.

- <<Steps to Create Simple Application>>
- <<DB Related Transactions>>
- <<Mail Related Transactions>>
- <<JMS Related Transactions>>
* <<JMS Consumer as a Queue listener>>
- <<Batch Processor>>
* <<File>>
* <<DB>>
- <<Utilities>>
- <<Creating Simplity application using archetype>>

== Steps to Create Simple Application ==

=== 1. Get simplity kernel: 

* For Maven users: 
    
    <dependency>
        <groupId>org.simplity</groupId>
        <artifactId>simplity</artifactId>
        <version>1.2</version>
        <type>pom</type>
    </dependency>


* Plain Java:

    Download the latest binary package from https://github.com/simplity/simplity/tree/master/jars and extract the archive.

=== 2. Creating Project
    * Create a new "Maven Project" in eclipse. 
    * Configure web.xml to have the following entry.

        <servlet>
            <servlet-name>SimplityStartup</servlet-name>
            <servlet-class>org.simplity.http.Startup</servlet-class>
            <load-on-startup>1</load-on-startup>
        </servlet>
        <servlet>
             <servlet-name>s</servlet-name>
             <servlet-class>org.simplity.http.Serve</servlet-class>
        </servlet>
        <servlet-mapping>
             <servlet-name>s</servlet-name>
             <url-pattern>*._s</url-pattern>
         </servlet-mapping>

    * Other servlet-mappings are
        ** For authentication 

        <servlet>
    	    <servlet-name>i</servlet-name>
	        <servlet-class>org.simplity.http.DefaultLogin</servlet-class>
        </servlet>
        <servlet>
	        <servlet-name>o</servlet-name>
	        <servlet-class>org.simplity.http.DefaultLogout</servlet-class>
        </servlet>
        <servlet-mapping>
	        <servlet-name>i</servlet-name>
	        <url-pattern>*._i</url-pattern>
        </servlet-mapping>
        <servlet-mapping>
	        <servlet-name>o</servlet-name>
	        <url-pattern>*._o</url-pattern>
        </servlet-mapping>

        ** For file upload/download

        <servlet>
	        <servlet-name>f</servlet-name>
	        <servlet-class>org.simplity.http.Stream</servlet-class>
        </servlet>	
        <servlet-mapping>
	        <servlet-name>f</servlet-name>
	        <url-pattern>*._f</url-pattern>
        </servlet-mapping>

    * Please make sure that folder structure under WEB-INF should be as follows.
    * comp folder is where we will be adding components of our applications. 
    * Copy simplity folder under webapp folder. This has just one .js file that we are going to use on the client.
    
=== 3. Application Configuration
    * Configure application.xml under WEB-INF as follows.

          <?xml version="1.0" encoding="UTF-8"?>
          <application 
              applicationId="HelloWorld" 
              autoLoginUserId="100"
              xmlns="http://www.simplity.org/schema"   
              xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">        
          </application>

     NOTE: applicationId should be a unique name for the application.

=== 4. Creating the client.
    * Create helloWorld.html with the following content

         <!DOCTYPE html>
         <html>
         <head>
            <script type="text/javascript" src="js/simplity.js"></script>
         </head>
         <body>
            <button onclick="submit()">Fetch</button>
            <script type="text/javascript">
               var submit = function(){
	           Simplity.getResponse("helloWorld",null,onSuccess);
               }
              var onSuccess = function(json){
	          console.log(json);
               }
           </script>
         </body>
         </html>


    * To send any data from client pass the data in     Simplity.getResponse(serviceName,dataToSend,successCallbackFunction,errorCallbackFunction)
    * Data should be in JSON format.

=== 5. Creating the service.
    * Create a file named helloWorld.xml under comp/service/tp with the following content.

    <?xml version="1.0" encoding="UTF-8"?>
    <service name="helloWorld" 
	   xmlns="http://www.simplity.org/schema">
        <actions>
            <setValue fieldName="hello" fieldValue="Hello World !!"></setValue>
        </actions>
        <outputData fieldNames="hello"></outputData>
    </service>

    * To receive data from client add inputData to service as follows

    <inputData>
        <inputFields>
            <inputField dataType="_text" name="employeeName"/>
            <inputField dataType=”number” name="employeeId"/>
        <inputFields>
    </inputData>
	
    NOTE: inputField names should be the key names of JSON data which is sent from client.Now run the application and observe the output in browser console.

== DB Related Transactions ==

=== DB Configuration
    
        * Configure DB details in application.xml as follows
            ** Connection string details

        dbVendor="h2"
        dbDriverClassName="org.h2.Driver"
        connectionString="jdbc:h2:file:/db/classicmodels;user=sa;" 
        logSqls="true"
      
         Or

            *** JNDI details

        dbVendor="h2"
        dataSourceName="java:comp/env/jdbc/nomination"
        logSqls="true"

=== Creating Record to store DB data
        * Create a record named Employees.xml under comp/rec with the following content.

        <?xml version="1.0" encoding="UTF-8"?>
        <record xmlns="http://www.simplity.org/schema" 
	      name="Employees" 
              tableName="EMPLOYEES" 
              okToSelectAll="true">
            <fields>
               <field name="employeeNumber" dataType="_number" fieldType="primaryKey"/>         
               <field name="lastName" dataType="_text"/>
               <field name="firstName" dataType="_text"/>
               <field name="email" dataType="_text/>   
               <field name="jobTitle" dataType="_text"/>
            </fields>
        </record>
      
    NOTE:  Ensure that tableName and the column/field names in record are present in the DB.

=== Creating service to get DB data

* Create a service named helloWorld.xml under comp/service/tp folder with the following content.

        <?xml version="1.0" encoding="UTF-8"?>
        <service name="helloWorld" 
                 dbAccessType="readWrite"
	         xmlns="http://www.simplity.org/schema"> 
            <actions>
                  <filter filterRecordName="Employees" outputSheetName="employees">	        
	          </filter>
            </actions>
            <outputData>	
	        <outputRecords>
		    <outputRecord sheetName="employees"/>		
                </outputRecords>
            </outputData>
        </service>
  
== Mail Related Transactions ==

=== Mail Configuration
* Configure Mail details in application.xml as follows
    ** SMTP connection string details
            
        <mailProperties host="blrkecsmtp01" port="25">
        </mailProperties>

=== Create Records
* Create records as follows
    ** Mail attachment record (example: attachment.xml)
            
            <?xml version="1.0" encoding="UTF-8" standalone="no"?>
            <record name="attachment" recordType="storage" xmlns="http://www.simplity.org/schema">
                <fields>
                    <field columnName="name" dataType="_text" fieldType="data" name="name"/>
                    <field columnName="filepath" dataType="_text" fieldType="data" name="filepath"/>
                </fields>
            </record>

    ** Mail content record (example: mailContent.xml)
            
            <?xml version="1.0" encoding="UTF-8" standalone="no"?>
            <record name="sampleMailContent" recordType="storage" xmlns="http://www.simplity.org/schema">
                <fields>
                    <field columnName="id" dataType="_number" fieldType="primaryKey" name="id" sqlTypeName="VARCHAR"/>
                    <field columnName="name" dataType="_text" fieldType="data" name="name" sqlTypeName="VARCHAR"/>
                </fields>
            </record>

    ** Create datasheet and add content into it
	
		<createSheet sheetName="mailContent" recordName="sampleMailContent"/>
		<setValue fieldName="id"  fieldValue="123"></setValue>
		<setValue fieldName="name"  fieldValue="ABC"></setValue>
		<setValue fieldName="city"  fieldValue="Bangalore"></setValue>
		<addRow sheetName="mailContent"/>
		
    ** Create datasheet for mail attachment and inline attachment
	
		<createSheet sheetName="mailAttachment" recordName="attachment"/>
		<setValue fieldName="name"  fieldValue="UserServlet1.java"></setValue>
		<setValue fieldName="filepath"  fieldValue="D:\\Attachment\\SampleFile.java"></setValue>
		<addRow sheetName="mailAttachment"/>
	
		<createSheet sheetName="inlineMailAttachment" recordName="mail.attachment"/>
		<setValue fieldName="name"  fieldValue="Quality1.gif"></setValue>
		<setValue fieldName="filepath"  fieldValue="D:\\Attachment\\SampleImage.gif"></setValue>
		<addRow sheetName="inlineMailAttachment"/>
            
    ** Add sendMail tag (include fromId, toIds, ccIds, bccIds, subject, attachmentSheetName, inlineAttachmentSheetName and content tag). In content tag, include type(text/template), templatepath, template, inputSheetName and text tag.
	
		<sendMail fromId="foo@mockserver.com" 
		    toIds="bar@mockserver.com" 
		    bccIds="bar1@mockserver.com" 
		    ccIds="bar2@mockserver.com" 
		    subject="sample subject"
		    attachmentSheetName="mailAttachment"
		    inlineAttachmentSheetName="inlineMailAttachment">			
		    <!-- attachmentSheetName format will have filename and filekey/filepath as the columns -->
		    <content type="template"
			templatePath="C:/Users/madhavan_n/Desktop" 
			template="sample.ftl"
			inputSheetName="mailContent">
			<text>hello</text>
		    </content>
		</sendMail>


== JMS Related Transactions ==
=== JMS Configuration
* Configure JMS details in application.xml as follows
    ** QueueConnectionFactory details
                
                queueConnectionFactory="jms/__defaultConnectionFactory"   

            
* The following instructions will guide in setting up JMS on the glassfish 4.1.1 server. 
        
    ** The asadmin command to create the QueueConnectionfactory(if default is not available) and the Queue

            create-jms-resource --restype javax.jms.ConnectionFactory --description "default factory for subscriptions" --property ClientId=ID01 jms/__defaultConnectionFactory
            create-jms-resource --restype javax.jms.Queue --property Name=Queue01 jms/Queue01
    

* The following instructions will guide in setting up JMS on the wildfly 10.0 server. 
    ** Follow the below steps to create Connection Factory and Queue in the wildfly server
            
                1. Start the wildfly server. 
                2. From the browser, go to wildfly console screen -> Configuration -> Subsystems -> Messaging - ActiveMQ -> select default -> click on Queues/Topics.
                3. Select Connection Factories -> click on Add -> enter Name, JNDI Name, Connectors. -> click on Save button.
                4. Select Queues/Topics -> click on Add -> enter Name, JNDI Names -> click on Save button.

* After creating Connection Factory and Queue, update the following files in the jmsDemo application,
            1. Update the queueConnectionFactory field in application.xml file.
            2. Update the queueName field in jmsProducer.xml and jmsConsumer.xml file.   
     
=== Create Records
* Create records as follows
    ** JMS structure record (example: comments.xml)
                
        <?xml version="1.0" encoding="UTF-8"?>
        <record
            name="comments"
            recordType="structure"
            xmlns="http://www.simplity.org/schema"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        	<fields>
        		<field name="id" dataType="_number" fieldWidth="5"/>
            	<field name="personId" dataType="_text" fieldWidth="10"/>
            	<field name="comments" dataType="_text"	fieldWidth="300"/>
            	<field name="tokens" dataType="_text" fieldWidth="300"/>
            </fields>
        </record>

* Create service jmsProducer.xml and add queueName defined while setting up JMS on server and recordName into it.
    
        <?xml version="1.0" encoding="UTF-8" standalone="no"?>
        <service
        	xmlns="http://www.simplity.org/schema"
        	name="jmsProducer"
        	dbAccessType="none"
        	jmsUsage="notManaged">
        	<inputData>
        		<inputRecords>
        			<inputRecord recordName="comments" />
        		</inputRecords>
        	</inputData>
        	<actions>
        		<jmsProducer>
        			<requestQueue
        				queueName="jms/Queue01"
        				recordName="comments" />
        		</jmsProducer>
        	</actions>
        </service>

* Create datasheet in service jmsConsumer.xml and add content into it.
    
        <?xml version="1.0" encoding="UTF-8" standalone="no"?>
        <service
        	xmlns="http://www.simplity.org/schema"
        	name="jmsConsumer"
        	dbAccessType="none"
        	jmsUsage="notManaged">
        	<actions>
        		<createSheet
        			sheetName="commentSheet"
        			recordName="comments" />
        		<jmsConsumer
        			waitForMessage="false"
        			consumeAll="true">
        			<requestQueue
        				queueName="jms/Queue01"
        				recordName="comments"
        				extractAll="true" />
        			<actions>
        				<addRow sheetName="commentSheet" />
        				<log names="commentSheet" />
        			</actions>
        		</jmsConsumer>
        	</actions>
        	<outputData dataSheets="commentSheet">
        	</outputData>
        </service>  
        
 
=== JMS Consumer as a Queue listener ===

 * Configure JMS details in application.xml as follows
    
            batchJobToRunOnStartup="jmsListener"

* Create batch jmsListener.xml
        
    <?xml version="1.0" encoding="UTF-8"?>
    <batch
        name="jmsListener"
        xmlns="http://www.simplity.org/schema"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        <jobs>
        	<job 
        		name="jmsListener" runInterval="2"
        		serviceName="jmsWrapper" />
        </jobs>
    </batch>

* Create service batch.xml.
    
    <?xml version="1.0" encoding="UTF-8" standalone="no"?>
    <service
    	xmlns="http://www.simplity.org/schema"
    	name="batch"
    	dbAccessType="none"
    	className="org.simplity.job.BatchManager"
    >
    </service>

* Create service extractTokens.xml and add content into it.

    <?xml version="1.0" encoding="UTF-8"?>
    <service
    	name="extractTokens"
    	dbAccessType="none"
    	jmsUsage="notManaged"
    	xmlns="http://www.simplity.org/schema"
    	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    	<inputData>
    		<inputRecords>
    			<inputRecord recordName="comments"/>
    		</inputRecords>
    	</inputData>
    	<actions>
    		<logic className="org.simplity.logic.ExtractTokens"/>
    		<log names="tokens"/>
    	</actions>
    	<outputData>
    		<outputRecords>
    			<outputRecord recordName="comments"/>
    		</outputRecords>
    	</outputData>
    </service>
    
* Create service jmsWrapper.xml and add content to it.

    <?xml version="1.0" encoding="UTF-8"?>
    <service
    	name="jmsWrapper"
    	dbAccessType="none"
    	jmsUsage="notManaged"
    	xmlns="http://www.simplity.org/schema"
    	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    	<actions>
    		<setValue fieldName="hello" fieldValue="hellofromJMSWrapper"></setValue>
    		<batchProcessor
    			dbAccessType="none"
    			jmsUsage="notManaged">
    			<batchRowProcessor>
    				<inputQueue
    					queueName="jms/Queue01"
    					recordName="comments" />
    				<actionBeforeChildren>
    					<subService serviceName="extractTokens" />
    				</actionBeforeChildren>
    			</batchRowProcessor>
    		</batchProcessor>
    	</actions>
    </service>

* Create Java class ExtractTokens and add content into it.

    public class ExtractTokens implements LogicInterface{
    	String delimsRegex = "//s";
    	String[] commonWords = {"a","the","and"};
    	@Override
    	public Value execute(ServiceContext ctx) {
    		String comments = ctx.getTextValue("comments");
    		String[] splitComments = comments.split(delimsRegex);
    		List<String> tokenList = new ArrayList<String>();
    		for(String token:splitComments){
    			if(ifToken(token)){
    				tokenList.add(token);
    			}
    		}		
    		ctx.setTextValue("tokens", tokenList.toString());
    		return Value.newBooleanValue(true);
    	}
    	private boolean ifToken(String token) {
    		//do not allow common words
    		if(Arrays.asList(commonWords).contains(token)){
    			return false;
    		}
    		//do not allow numbers to qualify as tokens
    		if(token.matches("\\d+")){
    			return false;
    		}
    		return true;
    	}
    }

 
== Batch Processor ==
*This action allows the rows/items of file/DB Query/Messages to be processed as batch.*

=== File ===
* Create service fileProcessing.xml
        
    <?xml version="1.0" encoding="UTF-8" standalone="no"?>
    <service
    	xmlns="http://www.simplity.org/schema"
    	moduleName="fileactions"
    	name="fileProcessing"
    	dbAccessType="subService"
    >
    	<actions>
    		<setValue
    			fieldName="inFolderName"
    			fieldValue="${basedir}/infile"
    		></setValue>
    		<setValue
    			fieldName="inputfilename"
    			fieldValue="txt01.txt"
    		></setValue>
    		<setValue
    			fieldName="outFolderName"
    			fieldValue="${basedir}/target"
    		></setValue>
    		<batchProcessor
    			inputFolder="$inFolderName"
    			outputFolder="$outFolderName"
    			dbAccessType="none"
    			serviceOnInvalidInput="fileactions.processErrorRow"
    			serviceOnErrorAtRowLevel="fileactions.processErrorRow" 
    		>	<batchRowProcessor>
    				<inputFile 
    					recordName="files.fixed"
    					fileName="$inputfilename"
    					dataFormat="fixedWidth" />
    				<outputFile
    					recordName="files.fixed"
    					fileName="{name}.{ext}"
    					dataFormat="fixedWidth" />
    				<actionBeforeChildren>
    					<subService serviceName="fileactions.insertRows" />
    				</actionBeforeChildren>
    				<childProcessors>
    					<batchRowProcessor>
    						<inputFile
    							recordName="files.fixed2"
    							fileName="{name}associate.{ext}"
    							dataFormat="fixedWidth" linkFieldsInParentRow="id" linkFieldsInThisRow="id2"/>
    						<outputFile
    							recordName="files.fixed3"
    							fileName="{name}.{ext}"
    							dataFormat="fixedWidth" />
    					</batchRowProcessor>
				    </childProcessors>
			    </batchRowProcessor>
		    </batchProcessor>
	    </actions>
    </service>

    ** Create service processErrorRow.xml to be executed as a sub-service in case an input row has validation errors.
    
        
        <?xml version="1.0" encoding="UTF-8" standalone="no"?>
        <service xmlns="http://www.simplity.org/schema" 
        	moduleName="fileactions"
        	name="processErrorRow"
        	dbAccessType="none">
        	<actions>
        		<setValue fieldName="hello" fieldValue="hello from processrows"></setValue>
        		<logic className="org.simplity.helloworld.ProcessErrorRows" />
        	</actions>
        </service>

    **  Create record fixed.xml and add details of what to process inside batchRowProcessor.
    
        <?xml version="1.0" encoding="UTF-8" standalone="no"?>
        <record
        	xmlns="http://www.simplity.org/schema"
        	name="fixed"
        	moduleName="files"
        	forFixedWidthRow="true"
        	recordType="structure"	
        >
        	<fields>
        		<field
        			name="id"
        			dataType="_number"
        			fieldWidth="2"
        			isRequired="true" messageName="kernel.invalidData"/>
        		<field
        			name="name"
        			dataType="_text"
        			fieldWidth="5" />
        		<field
        			name="address"
        			dataType="_text"
        			fieldWidth="5" />
        		
        	</fields>
        </record>

    
    ** Create service insertRows.xml for action to be executed, before processing any child row.

    <?xml version="1.0" encoding="UTF-8"?>
    <service
    	name="jmsWrapper"
    	dbAccessType="none"
    	jmsUsage="notManaged"
    	xmlns="http://www.simplity.org/schema"
    	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    	<actions>
    		<setValue fieldName="hello" fieldValue="hellofromJMSWrapper"></setValue>
    		<batchProcessor
    			dbAccessType="none"
    			jmsUsage="notManaged">
    			<batchRowProcessor>
    				<inputQueue
    					queueName="jms/Queue01"
    					recordName="comments" />
    				<actionBeforeChildren>
    					<subService serviceName="extractTokens" />
    				</actionBeforeChildren>
    			</batchRowProcessor>
    		</batchProcessor>
    	</actions>
    </service>

=== DB ===
* Create service fileProcessingDB.xml
        
    <?xml version="1.0" encoding="UTF-8" standalone="no"?>
        <service
        	xmlns="http://www.simplity.org/schema"
        	moduleName="fileactions"
        	name="fileProcessingDB"
        	dbAccessType="subService">
        	<actions>
        		<setValue
        			fieldName="inFolderName"
        			fieldValue="${basedir}/infile"></setValue>
        		<setValue
        			fieldName="inputfilename"
        			fieldValue="txt01.txt"></setValue>
        		<setValue
        			fieldName="outFolderName"
        			fieldValue="${basedir}/target"></setValue>
        		<setValue
        			fieldName="custCode"
        			fieldValue="C00013"></setValue>
        		<batchProcessor
        			inputFolder="$inFolderName"
        			outputFolder="$outFolderName"
        			dbAccessType="readOnly"
        			serviceOnInvalidInput="fileactions.processErrorRow"
        			serviceOnErrorAtRowLevel="fileactions.processErrorRow">
        			<batchRowProcessor inputSql="queryCust">
        				<outputFile
        					recordName="files.custagent"
        					fileName="dbout.txt"
        					dataFormat="fixedWidth" />
        				<actionBeforeChildren>
        					<log names="custName" />
        				</actionBeforeChildren>
        			</batchRowProcessor>
        		</batchProcessor>
        	</actions>
        </service>

    ** Create service processErrorRow.xml to be executed as a sub-service in case an input row has validation errors.
    
        
        <?xml version="1.0" encoding="UTF-8" standalone="no"?>
        <service xmlns="http://www.simplity.org/schema" 
        	moduleName="fileactions"
        	name="processErrorRow"
        	dbAccessType="none">
        	<actions>
        		<setValue fieldName="hello" fieldValue="hello from processrows"></setValue>
        		<logic className="org.simplity.helloworld.ProcessErrorRows" />
        	</actions>
        </service>

    **  Create record custagent.xml and add details of what to process inside batchRowProcessor.
    
        <?xml version="1.0" encoding="UTF-8"?>
        <record
        	moduleName="files"
        	name="custagent"
        	xmlns="http://www.simplity.org/schema"
        	forFixedWidthRow="true"
        	recordType="structure">
        	<fields>
        		<field
        			name="custName"
        			dataType="_text"
        			fieldWidth="40"
        			isRequired="true" />
        		<field
        			name="agentName"
        			dataType="_text"
        			fieldWidth="40"
        			isRequired="true" />
        	</fields>
        </record>

== Utilities ==

    * XML Template proposals
        ** Copy schema files of Simplity from https://github.com/simplity/simplity/tree/master/simplity/kernel/src/main/resources to WEB-INF folder.
        ** Schema has the grammar that will guide us in creating the components.
        ** Add the two .xsd files as reference using

        windows -> preference -> xml -> xml-catalog -> user specified entries

== Creating Simplity application using archetype ==

    * Install the simplity archetype-partial at https://github.com/simplity/simplity/tree/master/utils in your local repo.
    * Create a sample maven web application in eclipse.
    * Right click on your application -> run as -> maven build 
    * In Goals provide the archetype info as below

        archetype:generate -DinteractiveMode=false -DarchetypeCatalog=local -DarchetypeGroupId=<groupid of archetype in your local repo> -DarchetypeArtifactId=<artifactId of archetype in your local repo> -DarchetypeVersion=<version of archetype in your local repo> -DgroupId=<groupId of your project> -DartifactId=<artifactId of your project> -Dpackage=<package name you want to create in your project>

    * Apply and run the configuration to generate the simplity folder structure in your application from archetype.