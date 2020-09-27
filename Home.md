![Laravel Seo Friendly Blogging system](https://shawosy.com/wp-content/uploads/2020/09/laravel-blog-system.jpg)





I hope you have been installed Laravel already. Laravel is a great or Powerful PHP framework. Currently, it is the most starred PHP project on Github and a lot of companies and people all over the world use it to build amazing applications. In this tutorial, I’ll show you how easy it is to build a web application with Laravel and after this article you are capable to create or handle projects. Check out the repo to get the code.

I hope you created a fresh laravel projects, If you not Click Here . In this tutorial blog i’ll show you how to create blog or posts system like wordpress ( you can use this as a news posting, dynamic site or a perfect seo template ). I made this for my clients to changes dynamic site data or writing blog for better seo we use meta tags, meta description, focus key phrase and tags.

Table of Content
Heading
Images
Posts
Tags
Meta Tags
Meta Description
Url Configuration
Rich Text Editor
Print Data in View
Pages
Let’s get start
It’s simple to start creating laravel projects for major or minor projects like a cup of coffee. We explain all codes are line by lines and finally you can download ready projects. Simply copy our codes and paste into your projects. If you are a small developer or a fresher. Integrate this codes into your projects remove extra lines of codes.

create your first controllers

php artisan make:controller PostController

It created controllers can be found here and how PostController look like

Here you will see there is no action or any function to perform actions

<?php

namespace App\Http\Controllers;


use App\Post;




use Illuminate\Http\Request;
use App\Http\Requests\PostRequest;
use App\Http\Controllers\Controller;
use Illuminate\Support\Facades\Cache;

class PostController extends Controller
{
    
    public function index()
    {
        $posts = Post::with(['user'])->paginate(10);
        

        return view('posts.index', compact('posts'));
    }

    
    public function create()
    {
        
        
        

        return view('posts.create');
    }

    

            
            
      




    public function store(Request $request)
            {
                  $this->validate($request, [
                      // 'name'=>'required|min:2',
                      
                      
                  ]);
            
                  $data = $request->all();
                

           
                $path = 'assets/post/';        
                $destinationPath    = $path;
                $image_file         =$request->file('images');
                $image = '';
                if($image_file){
                $file_size = $image_file->getSize();
                    
                    $image_name         = $image_file->getClientOriginalName();
                    $extention          = $image_file->getClientOriginalExtension();
                    $image = value(function() use ($image_file){
                    $filename = time().'.'. $image_file->getClientOriginalExtension();
                    return strtolower($filename);
                    });
                    $image_file->move($destinationPath, $image);

                  
                
                }
            
       
                  $post = Post::create([          
                    'title'            => $data['title'],
                    'body'       => $data['body'],
                    'meta_tag'       => $data['meta_tag'],
                    'meta_description'       => $data['meta_description'],
                    'slug'       => $data['slug'],
                    'keywords'       => $data['keywords'],
                    'image'        => $image,
                    
                    'tags'    => $data['tags']
                    
                           
                   ]);
                 if(isset($post)) {
                  return redirect()->route('posts.index');
                  }else{
                      return redirect()->back();
                  }
            }
    
    public function show(Post $post)
    {
        $post = $post->load(['user']);
        $settings = General::orderBy('id','desc')->limit('1')->get();

        return view('posts.show', compact('post'));
    }

    
    public function edit(Post $post)
    {
        if($post->user_id != auth()->user()->id && auth()->user()->is_admin == false) {
            
            return redirect('/admin/posts');
        }

        
        
        

        return view('posts.edit', compact('post'));
    }

   
    

    public function update(Request $request, $id)
    {
        
        $post = Post::findOrFail($id);

        $path = 'assets/post/';        
                $destinationPath    = $path;
                $image_file         =$request->file('images');
                $image = '';
                if($image_file){
                $file_size = $image_file->getSize();
                    
                    $image_name         = $image_file->getClientOriginalName();
                    $extention          = $image_file->getClientOriginalExtension();
                    $image = value(function() use ($image_file){
                    $filename = time().'.'. $image_file->getClientOriginalExtension();
                    return strtolower($filename);
                    });
                    $image_file->move($destinationPath, $image);

        $post->image            = $image;
        }
        $post->title            = $request->input('title');
        $post->body            = $request->input('body');
        $post->meta_tag            = $request->input('meta_tag');
        $post->meta_description            = $request->input('meta_description');
        $post->slug            = $request->input('slug');
        $post->keywords            = $request->input('keywords');
        
        $post->tags         =$request->input('tags');
        
       
        $upate = $post->save();


        if(isset($upate)) {
            return redirect()->route('posts.index');
        }else{
            return redirect()->back();
        }
    }

   
    public function destroy($id)
    {
        $product   = Post::findOrFail($id);
        $delete     = $product->delete();
        if(isset($delete)) {
           return redirect()->route('posts.index');
        }else{
            return redirect()->back();
        }
    }


    public function publish(Post $post)
    {
        $post->is_published = !$post->is_published;
        $post->save();
        

        return redirect('admin/posts');
    }
}
Copy Above code and paste into your controller

As Explanation index function load index.blade.php by defaults. I created $posts variable to store multiple value from database to view named index.blade.php . Post is an model, with( ) is array that store user or load it and paginate( ) is also a array that limits the posts means that control how many posts can be shown on index.blade.php. Return View( ) array loads or redirects to posts.index and compact( ) array loads Variable $posts with multiple value to show on page or view.


          [Read Full Article Here](https://shawosy.com/create-seo-friendly-blogging-system/)





