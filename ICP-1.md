Description:
	Learning about how to use Google Colab for Data Analysis purposes using a text file.

Objective:
	Implementing three data analysis tasks to gain more insight on the text file data.

Design/Implementation:

For ICP 1, we analyzed the data given by creating a frequency table, filtered and graphed the data that only contained words, and graphed the top 15 most common tokens in a bar graph.

For our first task, we created a frequency table that showed the tokens and their frequencies together. This was implemented by taking the frequency distribution, converting it into a dictionary container, and using the pandas Series function to display the tokens and values in columns. The tokens act as the indices for the frequency value that they have from the FreqDist function. In the screenshot above, it shows the functions used to implement and display the frequency table, as well as how the frequency table is presented th the user. Another screenshot with the remainder of the list is given in the Screenshot section of the wiki page.

 







In the second task, we wanted to filter the frequency distribution so that only words were present in the distribution. Task 2 was implemented by using a for loop to look at all the tokens in fdist container and adding the word and frequency only if the isalpha function was true.isalpha will be true for all alphanumeric  if all the characters in the word are alphabet letters, so the punctuation and brackdt valuess in the distribution are removed. The print statement is used to show the filtered dictionary and identify that only words are present in the container. From there, we use the FreqDist function to make the dictionary a frequency distribution and then plot the data. The screenshot below shows the implemented functions and the graph that was plotted to display the filtered information.

 



With our third task, we wanted to make a bar graph that would show the top fifteen most common tokens. To implement this, we initialized the fifteen most common tokens from the frequency distribution to a new variable, converted it into a dictionary container, and used the pandas Series function to make the values easier to access. The matplottbib.pyplot bar function was then used to plot the indices and values. The screenshot below shows the functions used and the bar graph created to display the top fifteen common tokens. 
 



Video Link:
[https://youtu.be/dakOE5B6hUk](https://youtu.be/dakOE5B6hUk)

