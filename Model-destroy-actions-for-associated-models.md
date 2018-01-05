### Company

| Model | Association | Tested? | Considerations |
| --- | --- | --- | --- |
| ShfApplication | has_many, dependent: :destroy | Yes ||
| User | has_many, through: :shf_applications | Yes ||
| Payment | has_many, **dependent: :destroy** | Yes | Retain payment records? (perhaps via dependent: nullify).  Or, archive payment records?  Or, use HIPS as audit source as needed? |
| BusinessCategory | has_many, through: :shf_applications | Yes ||
| Address | has_many, dependent: :destroy | Yes||
| Picture | has_many, dependent: :destroy | Yes||

### Payment

| Model | Association | Tested? | Considerations |
| --- | --- | --- | --- |
| User | belongs_to | Yes ||
| Company | belongs_to, optional | Yes ||

### ShfApplication
| Model | Association | Tested? | Considerations |
| --- | --- | --- | --- |
| User | belongs_to | Yes ||
| Company | belongs_to, optional | Yes | Company is destroyed in after_destroy callback if no remaining applications |
| BusinessCategory | has_and_belongs_to_many | Yes ||
| MemberAppWaitingReason | belongs_to | Yes | Should we destroy custom reasons when app is destroyed? |
| UploadedFile | has_many | Yes | Uploaded files destroyed in before_destroy callback (**confirm files are removed from file system**) |