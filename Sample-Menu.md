# This is the menu we will be making

![Image of radness](https://raw.githubusercontent.com/Jayrok94/ResponsiveLayout/master/readme-resources/demo.gif)



### Lets start with the layout [helpful  picture for step 1](https://raw.githubusercontent.com/Jayrok94/ResponsiveLayout/master/readme-resources/stage1.PNG)

```java


 protected void init(VaadinRequest vaadinRequest) {

         @Override
            protected void init(VaadinRequest vaadinRequest) {


                setSizeFull(); // set the size of the UI to fill the screen


					// Here is where the magic happens
                ResponsiveLayout responsiveLayout = new ResponsiveLayout();
                responsiveLayout.setSizeFull();



					// ResponsiveLayouts have rows
					// Our first row will contain our 2 Columns
					// The Menu Column & the Main Column
                ResponsiveRow rootRow = new ResponsiveRow();
                rootRow.setHeight("100%");
                responsiveLayout.addRow(rootRow);
```
> Lets take a second to explain how columns and rows work
>
> A Row splits up the page horizontally. You'll need a few of these to break up the content.
>
> A column divides the row into vertical spaces within the row. They can take up to 1/12 of the space all the way to 12/12 of the spaces.

**Ok back to the code**

```

					// Here we take the side menu and assign the amount of spaces
					// we want the column to take depending
					// on the size of the screen we are on.
					// So for the side menu it takes up 12/12 spaces on a mobile phone and tablet
					// Then on computer screens and wide screen monitors it only takes up 2/12;
                ResponsiveColumn sideMenuCol = new ResponsiveColumn(12, 12, 2, 2);

                // The main Column also takes up 12/12 on the mobile and tablet.
                // But for computer screens we want to have it to the right of the Menu
                // so we tell it 10/12
                ResponsiveColumn mainSectionCol = new ResponsiveColumn(12, 12, 10, 10);

                rootRow.addColumn(sideMenuCol);
                rootRow.addColumn(mainContentCol);

                mainSectionLayout.addRow(testSubjectsRow);

                setContent(responsiveLayout);


```


### So now that the layout is there lets add the Menu [helpful picture for step 2](https://raw.githubusercontent.com/Jayrok94/ResponsiveLayout/master/readme-resources/stage2.PNG)
___________________________________________



```java


// continuing from last code blurb


					// The menu itself is just a Row
					// Oh did i mention that rows and columns are nestable - Rad

                ResponsiveColumn menu = new ResponsiveColumn();

					// This is the profile image we just set 12
					// because no matter what we want 12/12 spaces taken
                ResponsiveColumn profileCol = new ResponsiveColumn(12);
                profileCol.setComponent(image);

					// For the menu buttons they need to be going from top to bottom
					// while on a computer then go left to right while on tablet then
					// go back to top and bottom while on phones

					// Because Rows wrap there content
					// if each Column has a width of 12
					// they will just stack on top of each other
					// so for mobile and computers we say 12

					// For tablets we give each column 3
					// 3+3+3+3 = 12
					// 4 buttons will fit perfectly in one row

                ResponsiveColumn homeCol = new ResponsiveColumn(12, 3, 12);
                homeCol(/* button, label, etc */);

                ResponsiveColumn testersCol = new ResponsiveColumn(12, 3, 12);
                testersCol(/* button, label, etc */);
                testersCol(Column.DisplaySize.XS, false);

                ResponsiveColumn analyzeCol = new ResponsiveColumn(12, 3, 12);
                analyzeCol(/* button, label, etc */);

                // We can also set the visibility depending on what screen they are on
                // this hids the menu buttons when on mobile

                analyzeCol(Column.DisplaySize.XS, false);

                ResponsiveColumn reportCol = new ResponsiveColumn(12, 3, 12);
                reportCol(/* button, label, etc */);
                reportCol(Column.DisplaySize.XS, false);

                menu.addColumn(profileCol);
                menu.addColumn(homeCol);
                menu.addColumn(testersCol);
                menu.addColumn(analyzeCol);
                menu.addColumn(reportCol);

                sideMenuCol.setComponent(menu);



```


### and now setting the main content [helpful picture for stage 3](https://raw.githubusercontent.com/Jayrok94/ResponsiveLayout/master/readme-resources/stage3.PNG)

```


					// Here we are creating a new responsiveLayout to house the multiple rows
					// for the main content

 					ResponsiveLayout mainContentLayout = new ResponsiveLayout();

                mainContentCol.setComponent(mainContentLayout);


					// simple row with one column that takes 3/12 spaces
					// and then the row centers that column to the middle
                ResponsiveRow titleRow = new ResponsiveRow();
                ResponsiveColumn titleCol = new ResponsiveColumn(3);
                titleRow.setDefaultComponentAlignment(Alignment.MIDDLE_CENTER);

                Label title = new Label("Test Subjects");

                titleCol.setComponent(title);
                titleRow.addColumn(titleCol);
                titleRow.setMargin(true);
                mainSectionLayout.addRow(titleRow);


					// Here we have a new Row just for the test subjects

                ResponsiveRow testSubjectsRow = new ResponsiveRow();

                for (int x = 0; x < 10; x++) {

                // We want each column to take
                // 12/12 on mobile
                // 6/12 on tablet
                // 4/12 on computer screens
                // 3/12 on wide computer screens

                    ResponsiveColumn testerCol = new ResponsiveColumn(12, 6, 4, 3);
                    testerCol.setComponant(new Panel());
                    testSubjectsRow.addColumn(testerCol);

                }

					// sets spacing between the columns and margin around the whole row

                testSubjectsRow.setHorizontalSpacing(true);
                testSubjectsRow.setVerticalSpacing(true);
                testSubjectsRow.setMargin(true);

                mainSectionLayout.addRow(testSubjectsRow);


                setContent(responsiveLayout);
            }
    }

```


# Boom your done!
>to look at all the code, this demo menu is located in the test folder on the master branch
>just run the server file and go to localhost:9998