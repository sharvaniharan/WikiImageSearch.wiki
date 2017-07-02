**Welcome to the WikiImageSearch wiki!**

I would like to give a virtual code walk-through here :

a) The app contains heavy use of annotations. They make dependency injection so much easier and code is so much more manageable :

`@EActivity(R.layout.activity_image_details)`
`public class ImageDetailsActivity extends AppCompatActivity {`

    `@Extra`
    `String nutShellDesc;`
    `@Extra`
    `String title;`
    `@Extra`
    `String url;`
    `@Extra`
    `Bitmap image;`

    `@ViewById(R.id.text_desc)`
    `LatoRegularTextView nutShellDescTextView;`
    `@ViewById`
    `ImageView replay;`
    `@ViewById(R.id.text_header)`
    `DomineBoldTextView headingTextView;`
    `@ViewById(R.id.activity_image_details)`
    `RelativeLayout parentLayout;`
    `private TextToSpeech textToSpeech;`

These many injections would have been harder to keep sane otherwise.

b) Retrofit Adapter has been used to make multiple downloads. As the app keeps continuously downloading, it was important to ensure singleton, clean and non-redundant use.

` <T> T get(Class<T> service) {
        if (retrofit == null) {
            buildAdapter();
        }

        return retrofit.create(service);
    }`

c) Option to use an optimizer in case you are in a low-network region :
`@Override
    public void getCurrentText(String currentText) {
        if (tracker >= optimizer) {
            restService.initiateRetrofitCallTogetImages(this,this, currentText, 50, 120);
            tracker = 0;
        } else {
            tracker++;
        }
    }`


