## Overview
We integrated the **Music Database** provided by **[Dave Tompkins](https://cs.uwaterloo.ca/~dtompkin/music/index.html)** to help identify user searches related to music. This database contains details such as **singer names, song titles, song duration, release years, genres**, and additional metadata. However, we only focused on singers, song titles, and genres for analysis.

To ensure relevance, we **limited the dataset to the past 10 years before 2006 (1997–2006)** since music trends are largely influenced by contemporary celebrities.

## Why Did We Need This External Table?
The purpose of this external database was to **filter and classify music-related search queries** in the AOL search logs.

A query was considered **music-related** if it contained:
* A **singer’s name**
* A **song** title
* A **genre** associated with the singer

## Data Extraction Process
To extract this data, we used the **BeautifulSoup** library to scrape the website. We navigated through the **HTML structure** and collected relevant music data.

For **genre classification**, we followed these steps:
* Accessed the **‘details’ column** in the database.
* Followed the link provided in this column for each song.
* Extracted the genre from the **‘Track Classification’ table** on the linked page.
This additional dataset allowed us to precisely filter and analyze music-related search behavior.

## Code Implementation
The Jupyter Notebook containing the complete code for web scraping and processing the music data is available in `Music_Data_Webscraping.ipynb`.

## Results
The results of the HTML scraping are stored as CSV files and can be found in the 'dataset/External Music Database' directory.