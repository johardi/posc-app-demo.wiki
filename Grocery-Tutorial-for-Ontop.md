This tutorial will give you a quick introduction of Ontop plugin for accessing a database about grocery items.

In this short tutorial you will:
* learn how to work with Ontop UI,
* understand Ontop mapping language to create some Relational-to-RDF mappings,
* make SPARQL queries and fetch the data following our domain knowledge.

The estimated completion time: **30-45 minutes**.

## Setup and Installation

The Ontop plugin is available through Protégé plugin auto-update, or by manually check at **File > Check for plugins...**. Select the "Ontop OBDA Protege Plugin" and proceed to the **Install** button. You might need to restart Protégé after the installation.

<img src="https://github.com/johardi/posc-app-demo/raw/master/Ontop/protege-auto-update.png" width="500"/>

Next, you need to download several resources:
- Standalone Grocery database (using H2) -- alternative URL:
- Grocery ontology -- alternative URL:
- (optional) Ontop mappings -- alternative URL:
- (optional) Query examples -- alternative URL:

We recommend you to download and use the first two files (the non-optional ones) and follow the instructions in this tutorial. You can then check your performance by comparing the results against the given solution files.

## Running H2 Database

Unzip the posc-grocery-h2.zip and navigate to its root directory using your favorite terminal application.

In Linux or UNIX system:
```
$ unzip posc-grocery-h2.zip
$ cd h2
$ ./h2.sh
```

In Windows
```
C:/>
C:/>
```

A browser window will appear with a welcoming page to our H2 grocery database. Look for "JDBC URL" and save the value for later use. In our case, the value to save is `jdbc:h2:tcp://localhost/./data/posc-groceries`

<img src="https://github.com/johardi/posc-app-demo/raw/master/Ontop/posc-grocery-h2.png" width="700"/>

## STEP 1 - Starting Ontop

Open the grocery ontology using Protégé and make sure it is the currently active ontology.

To open the Ontop tab, select **Window > Tabs > Ontop Mappings**.

<img src="https://github.com/johardi/posc-app-demo/raw/master/Ontop/ontop-1.18.0-ui.png" width="700"/>

## STEP 2 - Installing H2 Driver

Go to **Preferences > JDBC Drivers** and select **Add**. Type the input parameters as below:
- Description: `H2 Driver`
- Class name: `org.h2.Driver`
- Driver File (jar): (Select **Browse** and point to the H2 root directory and choose h2-1.4.191.jar)

Select **OK** to finish and you should see the "H2 Driver" in the list with status "Ready".

Select **OK** to close the Preferences dialog.

## STEP 3 - Establish the Database Connection

Return to the "Ontop Mappings" tab and make sure the sub-tab "Datasource manager" is selected. Fill out the parameters as below:
- Connection URL: (Copy-and-paste the value from "JDBC URL" mentioned previously). For example in our case is `jdbc:h2:tcp://localhost/./data/posc-groceries`
- Database Username: `sa`
- Database Password: (leave blank)
- Driver class: `org.h2.Driver`

Select the **Test Connection** and make sure you get a green message saying: "Connection is OK"

## STEP 4 - Creating Class Declaration Mapping

Go to the next sub-tab "Mapping manager" where we are going to create several mappings for Ontop to understand the underlying database and the semantic link to the ontology.

To create a new mapping, select the **Create** button and fill out the parameters as below and select **Accept** to save.
- Mapping ID: `Fudge Mint Cookies`
- Target (Triples Template):
```
:{UPCA} a :BackToNatureFudgeMintCookiesItem
```
- Source (SQL Query):
```
select * from CATALOG where GROCERY_ITEM = 'Back To Nature Fudge Mint Cookies'
```

> **Observe**: It is always better to know first your data. Typing the "Source (SQL Query)" first and run **Test SQL Query** will give you a better overview about the column names and the data they hold. If you run the SQL query above, you will see that there are 4 columns returned by that query, i.e., "UPCA", "GROCERY_ITEM", "STORE_ID", and "PRICE"

> **Observe**: The ":{UPCA}" is called the column reference notation. The colon `:` sign indicates an IRI template construct, such that Ontop will generate an IRI using the value from "UCPA" column. There will be a case where the colon sign is not being used, such that Ontop will use the value from the column directly.


