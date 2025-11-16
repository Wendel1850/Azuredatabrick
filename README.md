# Azuredatabrick
# Importe a biblioteca do Azure Databricks
from pyspark.sql import SparkSession

# Creat um objeto SparkSession
spark = SparkSession.builder.appName("Meu Aplicativo").getOrCreate()

# Carregar dados
df = spark.read.csv("dados.csv", header=True, inferSchema=True)

# Processar dados
df = df.filter(df["idade"] > 30)

# Mostrar os resultados
df.show()
