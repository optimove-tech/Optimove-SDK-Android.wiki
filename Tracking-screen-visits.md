To track which screens the user has visited in your app, call one of the overloads of `setScreenVisit` methods of the Optimove singleton after the SDK has successfully initialized:
- `setScreenVisit(@NonNull Activity activity, @NonNull String screenTitle)`
- `setScreenVisit(@NonNull Activity activity, @NonNull String screenTitle, @Nullable String screenCategory)`
- `setScreenVisit(@NonNull String screenPath, @NonNull String screenTitle)`
- `setScreenVisit(@NonNull String screenPath, @NonNull String screenTitle, @Nullable String screenCategory)`

> - **screenPath**: which represent the path to the current screen in the form of 'path/to/scene
> - **screenTitle**: which represent the current scene
> - **screenCategory**: which adds the scene category it belongs to. 

Calling one of the overloads with the `Activity` parameter means that the SDK would build your screen's path according to the `Activity`'s hierarchy. Alternatively, you can control that hierarchy yourself by calling one of the `String screenPath` overloads (for example, if you use `Fragment`s for app navigation).

### Current Activity code snippet example

```java
public class MainActivity extends AppCompatActivity {
  
  @Override
  protected void onCreate(Bundle savedInstanceState) {
    Optimove.getInstance().setScreenVisit(this, "Account creation", "Accounts");
  }
}
```

### Screen's Hierarchy code snippet example

```java
public class CheckoutFragment extends Fragment {

  @Override
  protected void onCreate(Bundle savedInstanceState) {
    Optimove.getInstance().setScreenVisit("Main/Account", "Account creation", "Accounts");
  }
}
```
