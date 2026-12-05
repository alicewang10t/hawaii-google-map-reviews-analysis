## The Relationship Between Tourism and Google Maps Reviews in Hawaii

#Introduction

When travelling, some people look for the most popular spots for tourists, while others look for spots recommended by locals. Others like to visit a mix of both. Are tourist spots or local spots more liked by tourists? Using two datasets on Google Maps Reviews in Hawaii, I want to analyze whether tourist spots are rated higher than local spots. Higher reviews are not a sign of higher quality- instead, it might mean that tourist spots (restaurants, cafes, etc.) are more catered to tourists. It could also mean that tourists are less picky, while locals have higher standards. 

The first dataset contains 1,504,347 rows and 8 columns, containing information about each review. The second dataset contains 21,507 rows and 16 columns, containing information about each business. 

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>user_id</th>
      <th>name</th>
      <th>time</th>
      <th>rating</th>
      <th>text</th>
      <th>pics</th>
      <th>resp</th>
      <th>gmap_id</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1.14e+20</td>
      <td>manuel grimaldo</td>
      <td>1591839903487</td>
      <td>5</td>
      <td>Great new upgrade</td>
      <td>None</td>
      <td>None</td>
      <td>0x7c00159b5b1b1d25:0x8d2d85d4a758290e</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1.17e+20</td>
      <td>Enrique Lara</td>
      <td>1568059018979</td>
      <td>5</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>0x7c00159b5b1b1d25:0x8d2d85d4a758290e</td>
    </tr>
    <tr>
      <th>2</th>
      <td>1.01e+20</td>
      <td>Gregory Donaldson</td>
      <td>1594885588335</td>
      <td>5</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>0x7c00159b5b1b1d25:0x8d2d85d4a758290e</td>
    </tr>
    <tr>
      <th>3</th>
      <td>1.03e+20</td>
      <td>Brian Baker</td>
      <td>1575951131613</td>
      <td>5</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>0x7c00159b5b1b1d25:0x8d2d85d4a758290e</td>
    </tr>
    <tr>
      <th>4</th>
      <td>1.09e+20</td>
      <td>Kam J</td>
      <td>1573076723916</td>
      <td>3</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>0x7c00159b5b1b1d25:0x8d2d85d4a758290e</td>
    </tr>
  </tbody>
</table>
</div>