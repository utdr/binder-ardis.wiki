### Renommer les colonnes 
```python
 df = df.rename(columns={"old":"new"})
```

### Sélectionner une cellule
```python
# ligne, colonne
df.iloc[index,index]
df.iloc[index, "nom_colonne"]
```

### Ajouter une ligne à la fin d'une dataframe
```python
df.loc[df.shape(0)] = ['value1','value2','value3',...,'value10']
```

### Supprimer des lignes
```python
# la 1ère
df[1:]
# la 3e
df.drop(df.index[2])
# les 3 dernières
df[:-3]
# toutes les lignes sauf les 3 premières
df[:3]
```

### Filtrer des lignes contenant une regexp et ne garder que la 1ere colonne
```python
df.loc[df.loc[:,0].str.contains(r"regexp")
```

