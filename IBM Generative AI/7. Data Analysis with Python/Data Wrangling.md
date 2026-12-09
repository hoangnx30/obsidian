
| Package/Method                      | Description                                                                                              | Code Example                                                                                                                                                                                                                                                                                                                              |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Replace missing data with frequency | Replace the missing values of the data set attribute with the mode common occurring entry in the column. | ```python3<br>MostFrequentEntry = df['attribute_name'].value_counts().idxmax()<br>    <br>df['attribute_name'].replace(np.nan,MostFrequentEntry,inplace=True)<br><br>```<br>                                                                                                                                                              |
| Replace missing data with mean      | Replace the missing values of the data set attribute with the mean of all the entries in the column.     | 1. AverageValue=df['attribute_name'].astype(<data_type>).mean(axis=0)<br>    <br>2. df['attribute_name'].replace(np.nan, AverageValue, inplace=True)                                                                                                                                                                                      |
| Fix the data types                  | Fix the data types of the columns in the dataframe.                                                      | 1. df[['attribute1_name', 'attribute2_name', ...]] =<br>    <br>2. df[['attribute1_name', 'attribute2_name', ...]].astype('data_type')<br>    <br>3. #data_type is int, float, char, etc.                                                                                                                                                 |
| Data Normalization                  | Normalize the data in a column such that the values are restricted between 0 and 1.                      | 1. df['attribute_name'] =<br><br>df['attribute_name']/df['attribute_name'].max()                                                                                                                                                                                                                                                          |
| Binning                             | Create bins of data for better analysis and visualization.                                               | 1. bins = np.linspace(min(df['attribute_name']),<br>    <br>2. max(df['attribute_name'],n)<br>    <br>3. # n is the number of bins needed<br>    <br>4. GroupNames = ['Group1','Group2','Group3,...]<br>    <br>5. df['binned_attribute_name'] =<br>    <br>6. pd.cut(df['attribute_name'], bins, labels=GroupNames, include_lowest=True) |
| Change column name                  | Change the label name of a dataframe column.                                                             | 1. df.rename(columns={'old_name':\'new_name'}, inplace=True)                                                                                                                                                                                                                                                                              |
| Indicator Variables                 | Create indicator variables for categorical data.                                                         | 1. dummy_variable = pd.get_dummies(df['attribute_name'])<br>    <br>2. df = pd.concat([df, dummy_variable],axis = 1)                                                                                                                                                                                                                      |

# Data Normalization 
#data-analysis #data-normalization
several approaches for normalization
1. Scaling: $x_{new} = \frac{x_{old}}{x_{max}}$
2. Min Max:  $x_{new}= \frac{x_{old}-x_{min}}{x_{max}-x_{min}}$
3. Z-Score: $x_{new} = \frac{x_{old} - \mu}{\sigma}$

Example:

| length | width | height |
| ------ | ----- | ------ |
| 168.8  | 64.1  | 48.8   |
| 168.8  | 64.1  | 48.8   |
| 180.0  | 65.5  | 52.4   |
New

| length | width | height |
| ------ | ----- | ------ |
| 0.41   | 64.1  | 48.8   |
| 0.41   | 64.1  | 48.8   |
| 0.58   | 65.5  | 52.4   |
```python
# Scaling
df["length"] = df["length"] / df["length"].max()

# Min Max
df["length"] = (df["length"] - df["length"].min()) / (df["length"].max() - df["length"].min())

# Z-score
df["length"] = (df["length"] - df["length"].mean()) / df["length"].std()
```

