## Models:

### Player

Probably just some integer fields: earned_points, green_cards, red_cards, etc. Cards could be an association, but I doubt it's needed.

``` elixir
has_many :routes # (via completed_by)
has_many :tracks # (via_completed_by)
```

### City

``` elixir
has_many :tracks
field :name, :string
```

Various logic to connect it to other cities via Tracks.

### Track

``` elixir
belongs_to :completed_by, Player
belongs_to :start_pt,     City
belongs_to :end_pt,       City

field :color, :string # validate inclusion in the list
```

### Route

``` elixir
belongs_to :completed_by, Player
belongs_to :start_pt,     City
belongs_to :end_pt,       City
```

Duplication with Tracks suggests some re-thinking.