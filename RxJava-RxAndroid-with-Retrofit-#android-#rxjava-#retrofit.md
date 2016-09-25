## [Android] RxJava/RxAndroid with Retrofit
This page describes how to combine the Rx with Retrofit.
We will not introduce the Rx concept. If you want to study it, please see [here](https://gank.io/post/560e15be2dca930e00da1083)

1. Import RxJava, RxAndroid, RxBinding(optional), RxRecycler(optional) and Retrofit libraries.

    ```java
    dependencies {
      compile 'io.reactivex:rxandroid:1.1.0'
      compile 'io.reactivex:rxjava:1.1.0'
      compile 'com.jakewharton.rxbinding:rxbinding:0.4.0'
      compile 'com.squareup.retrofit2:retrofit:2.1.0'
      compile 'com.squareup.retrofit2:converter-gson:2.1.0'
      compile 'com.jakewharton.rxbinding:rxbinding-recyclerview-v7:0.4.0'
    }
    ```

2. Create the RESTful services(interface) to declare the api:

    ```java
    public interface FbDetailService {

      @GET("feedbacks/{feedback_id}/replies")
      Observable<List<ReplyModel>> getAllReplies(@Path("feedback_id") int feedback_id,
                                                 @Query("project_id") int project_id,
                                                 @Query("user_id") int user_id,
                                                 @Query("user_token") String user_token);
      @POST("feedbacks/{feedback_id}/replies")
      Observable<ReplyModel> postNewReply(@Path("feedback_id") int feedback_id,
                                          @Body ReplyWrapper reply);
    }
    ```
    > **Common-used commands**
    > 1. `@GET("url/{param_name}")` (POST, PUT, DELETE is the same)
    > 2. `@Path("param_name")` (It maps with {param_name} in the url.)
    > 3. `@Query("query_name")` (e.g., url?query_name=value)
    > 4. `@Body` (Json object)

3. Create resources model:

    ```java
    public class Reply {
      @SerializedName("content") String content;

      public Reply(String reply){
        content = reply;
      }
    }
    ```

4. Add RESTful NAO(Network Access Object) to handle it:

    ```java
    public class FbDetailNao {
      private static FbDetailService fbDetailService;

      private static void setupRetrofit(){
        Retrofit retrofit = new Retrofit.Builder()
                .baseUrl(RetrofitConfig.getEndPoint())
                .addConverterFactory(GsonConverterFactory.create())
                .addCallAdapterFactory(RxJavaCallAdapterFactory.create())
                .build();

        fbDetailService = retrofit.create(FbDetailService.class);
      }

      public static Observable<ReplyModel> getAllReplies(int project_id, int user_id, String user_token, int feedback_id){
        if(fbDetailService == null) setupRetrofit();

        return fbDetailService.getAllReplies(feedback_id, project_id, user_id, user_token)
                .flatMap(new Func1<List<ReplyModel>, Observable<ReplyModel>>() {
                    @Override
                    public Observable<ReplyModel> call(List<ReplyModel> allReplies) {
                        return Observable.from(allReplies);
                    }
                })
                .subscribeOn(Schedulers.io())
                .observeOn(AndroidSchedulers.mainThread());
      }

      public static Observable<ReplyModel> postNewReply(int feedback_id, ReplyWrapper reply){
        if(fbDetailService == null) setupRetrofit();

        return fbDetailService.postNewReply(feedback_id, reply)
                .subscribeOn(Schedulers.io())
                .observeOn(AndroidSchedulers.mainThread());
      }
    }
    ```

    > **Note: You can personally setup your own Obersable in the NAO. (e.g., map, flatmap..etc)**

5. Now you can use the following code to access your server resources:
    ```java
    FeedbackNao.getAllFeedback(project_id, user_id, user_token)
                .subscribe(new Subscriber<FeedbackModel>(){});
    ```

### Resources
[RxJava - Tutorial](http://www.vogella.com/tutorials/RxJava/article.html)  
[Retrofit](https://square.github.io/retrofit/)