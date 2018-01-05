### Company

| Model | Association | Tested? | Considerations |
| --- | --- | --- | --- |
| ShfApplication | has_many, dependent: :destroy | Association: Yes, Destroy: Yes ||
| User | has_many, through: :shf_applications | Association: Yes ||
| Payment | has_many, dependent: :destroy | Association: Yes, Destroy: Yes | Retain payment records? (perhaps via dependent: nullify).  Or, archive payment records?  Or, use HIPS as audit source as needed? |
| BusinessCategory | has_many, through: :shf_applications | Association: Yes ||
| Address | has_many, dependent: :destroy | Association: Yes, Destroy: Yes ||
| Picture | has_many, dependent: :destroy | Association: Yes, Destroy: Yes ||

### Payment

| Model | Association | Tested? | Considerations |
| --- | --- | --- | --- |
| User | belongs_to | Association: Yes ||
| Company | belongs_to, optional | Association: Yes ||

### ShfApplication
| Model | Association | Tested? | Considerations |
| --- | --- | --- | --- |
| User | belongs_to | Association: Yes ||
| Company | belongs_to, optional | Association: Yes ||