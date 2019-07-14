# Python ML - a Quick Reference
## Get a dataset
We assume you have your data as a Pandas DataFrame (in a variable *df*).

## Data exploration
```python
# general
df.dtypes
df.shape

# head, tail
df.head()
df.head(n=5)
df.tail()
df.tail(n=5)

# get value counts for column
df['col'].value_counts()

```

## Data manipulation
```python
# Add a column based on other columns
df['new_col'] = df.apply(lambda row: len(row.col_1), axis=1)
```

## Data visualization
```python
# imports
import seaborn as sns
import matplotlib.pyplot as plt

# set background color and plot size
sns.set(style="whitegrid", color_codes=True)
sns.set(rc={'figure.figsize':(12,8)})

# countplot for a column
sns.countplot('col_1', data=df)


```


## References
- https://www.dataquest.io/blog/sci-kit-learn-tutorial/