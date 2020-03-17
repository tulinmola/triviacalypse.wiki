# Open Trivia Database

Documentation at [Open Trivia Database](https://opentdb.com) with [API description](https://opentdb.com/api_config.php).

Extract category count CSV with:

```
categories = "https://opentdb.com/api_category.php" |> HTTPoison.get!() |> Map.get(:body) |> Jason.decode!() |> Map.get("trivia_categories")
totals = "https://opentdb.com/api_count_global.php" |> HTTPoison.get!() |> Map.get(:body) |> Jason.decode!() |> Map.get("categories")

headers = ["name" | totals |> Enum.at(0) |> elem(1) |> Map.keys()]
core = Enum.map(categories, fn category ->
  %{"name" => name, "id" => id} = category

  counts =
    totals
    |> Map.get(to_string(id))
    |> Map.values()

  [name | counts]
end)

content = [headers | core] |> Enum.map(& Enum.join(&1, ",")) |> Enum.join("\n")
File.write!("opentdb_category_count.csv", content)
```