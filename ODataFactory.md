# ODataFactory
With the ODataFactory you can create an ODataService. This ODataFactory can be injected in a constructor.
```javascript
export class AppComponent implements OnInit {
constructor(private factory: ODataFactory) {}

  ngOnInit(): void {
    // Create a service with the injected factory.
    const artistsService = this.factory.CreateService<Artist>("artists");
    
    // Retrieve all artists and log the artists to the console.
    artistsService.query().getCollection().subscribe(artists => console.log(artists));
  }
}
```