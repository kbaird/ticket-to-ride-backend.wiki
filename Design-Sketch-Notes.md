## Models:

### Player
``` elixir
has_many :routes # (via completed_by)
has_many :tracks # (via_completed_by)

field :earned_points, :integer
field :black_cards,   :integer
field :blue_cards,    :integer
field :green_cards,   :integer
field :red_cards,     :integer
field :white_cards,   :integer
field :wild_cards,    :integer
```

### City

``` elixir
has_many :tracks
field :name, :string
```

Various logic to connect it to other cities via Tracks - decide what belongs in City and what in Route (or Track).

### Track

``` elixir
belongs_to :completed_by,  Player
belongs_to :starting_city, City
belongs_to :ending_city,   City

field :color,  :string # validate inclusion in the list
field: length: :integer

Logic to ensure Player's card counts are appropriately reduced and legal.

```

### Route

``` elixir
belongs_to :completed_by,  Player
belongs_to :starting_city, City
belongs_to :ending_city,   City
```

Duplication with Tracks suggests some re-thinking.