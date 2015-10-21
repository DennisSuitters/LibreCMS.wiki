In this section we'll outline the Custom HTML Tags that have been created for you to use in LibreCMS, and explain how the Template System works.

The template files, which will be located in a folder within the layout/ folder, work pretty much the same as standard HTML5 marked up files, and use the .html file extension.

You MUST at least include an index.html file, just like when building any other website using .html.

There's multiple ways you can build your files up to create a complete page. For e.g., you can place your <head> area within every page, or you can create a meta_head.html (included in the default theme), and <block include="meta_head.html"> on each page. Below is a sample meta_head.html file:

    <!DOCTYPE HTML>
    <html lang="en-AU">
        <head>
            <meta name="generator" content="LibreCMS">
            <meta http-equiv="Content-Type" content="text/html;charset=UTF-8">
            <title><print seoTitle></title>
            <base href="<print config:url>">
            <meta name="referrer" content="default" id="meta_referrer">
            <link rel="alternate" media="handheld" href="<print config=url>">
            <link rel="alternate" type="application/rss+xml" title="<print seoTitle>" href="<print config=url>rss/">
            <link rel="canonical" href="<print canonical>">
            <link rel="alternate" hreflang="x-default" href="<print config=url>">
            <link rel="alternate" hreflang="en-AU" href="<print config=url>">
            <meta name="description" content="<print seoCaption>">
            <meta name="keywords" content="<print seoKeywords>">
            <meta property="og:locale" content="en-AU">
            <meta property="og:title" content="<print seoTitle>">
            <meta property="og:type" content="<print view>">
            <meta property="og:image" content="<print shareImage>">
            <meta property="og:url" content="<print config=url><print view>/<print urlSEOTitle>">
            <meta property="og:description" content="<print seoCaption>">
            <meta property="og:updated_time" content="<print dateAtom>">
            <meta name="twitter:card" content="summary">
            <meta name="twitter:title" content="<print seoTitle>">
            <meta name="twitter:image" content="<print shareImage>">
            <meta name="twitter:description" content="<print seoCaption>">
            <link rel="icon" href="<print favicon>">
            <link rel="apple-touch-icon" href="<print favicon>">
            <meta name="viewport" content="width=400,initial-scale=1.0">
            <link rel="stylesheet" type="text/css" href="layout/default/css/bootstrap.min.css">
            <link rel="stylesheet" type="text/css" href="layout/default/css/libreicons.css">
            <link rel="stylesheet" type="text/css" href="layout/default/css/style.css">
        </head>
        <body>

If you have a look closely at the markup, you'll see <print> tags embedded in the code. These tags are autmatically replaced by LibreCMS, depending on the content.

You can do the same for any other file by using <block include="file.html">, so you can have one header.html, footer.html, or meta_footer.html, and include them.

Let's take a look at the index.html file in the Default theme:

	<block include="meta_head.html">
	<block include="header.html">
	<block include="featured.html">
	<block inbed="content">
		<main id="content" class="col-lg-12 col-md-12 col-sm-12 col-xs-12">
			<print page=notes>
			<settings itemCount="4" contentType="all">
			<loop>
				<article class="col-lg-3 col-md-3 col-sm-4 col-xs-6" itemscope itemtype="http://schema.org/<print content=schemaType>">
					<div class="thumbnail">
						<div class="contentType"><print content=contentType></div>
						<div class="cover">
							<print content="image">
						</div>
						<cost>
							<aside class="price text-right" itemprop="offerDetails" itemscope itemtype="http://schema.org/Offer">
								<meta itemprop="currency" content="AUD">
								<h4 itemprop="price">&#36;<print content="cost"></h4>
							</aside>
						</cost>
						<div class="caption">
							<print content="title" container="h4">
							<print content="categories" container="h6">
							<print content="brand" container="h6">
							<print content="tags" container="h6">
							<div>
								<print content="notes" length="201">
							</div>
							<div class="text-right">
								<controls>
									<view>
										<a class="btn btn-info" href="<print content=linktitle>">View</a>
									</view>
									<service>
										<a class="btn btn-success" href="bookings/<print content=bookservice>">Book Service</a>
									</service>
									<inventory>
										<button class="btn btn-success" onclick="$('#cart').load('core/add_cart.php?id=<print content=id>');">Add to Cart</button>
									</inventory>
								</controls>
							</div>
						</div>
					</div>
				</article>
			</loop>
		</main>
	</block inbed="content">
	<block inbed="testimonials">
		<settings itemcount="5">
		<div class="testimonials row">
			<h2 class="page-header">Testimonials <small>Our Clients Love Us!</small></h2>
			<div class="carousel slide" id="testimonials" data-ride="carousel">
				<div class="carousel-inner">
					<loop>
						<div class="item<print content=active>" itemscope itemtype="http://schema.org/<print content=schemaType>">
							<div class="testimonials">
								<print author="avatar" alt="name" class="pull-left img-circle">
								<div class="col-md-offset-2" itemprop="description">
									<print content=notes>
									<strong><small itemprop="name"> - <print content="name"></small></strong>
								</div>
							</div>
						</div>
					</loop>
				</div>
			</div>
			<controls>
				<div class="pull-right"><a class="left" href="#testimonials" data-slide="prev"><span class="libre libre-chevron-left libre-2x"></span></a><a class="right" href="#testimonials" data-slide="next"><span class="libre libre-chevron-right libre-2x"></span></a></div>
			</controls>
		</div>
	</block inbed="testimonials">
	<block include="footer.html">
	<block include="meta_footer.html">

Now as you can see in the markup, we're including the meta_head.html, header.html, featured.html, footer.html, and meta_footer.html. Plus, we've got some other tags not mentioned, which are quite important.

Let's step through some of the other tags:

We won't go into the standard HTML tags. If you've been using HTML/5 at all, you should know what they do.

````<block inbed="content"></block inbed="content>```` this tells LibreCMS that the content between these tags is inline content, and to use the general content parser. You will also notice there is a ````<block inbed="testimonials">```` block as well, this one also lets the system know the content within is inline, but here we want it to use the testimonials parser. Basically, the "content", and "testimonials" parsers are just .php scripts in the core/view/ folder. This way if we want the system to process the embedded content in a particular way.

````<settings itemCount="4" contentType="all">```` On the index.html page, we've set it up to display some content items. This tag, as you can probably tells the system to display "4" items, and "all" the different content types.

````<print page="notes">```` You'll see by looking through the other template .html files in the Default theme, that the ````<print>```` tag is the most common tag. It is the workhorse of displaying content, and how. If you've happened to have a look through the SQL Database, you would have noticed that the majority of the ````<print>```` tags, correspond with the Table Name, and Column Name for the datasets. For e.g. ````<print content="contentType">```` actually refers to the data from the "content" table, and column "contentType". Some <print> tags will also have extra attributes available to them, depending on the type of content, and options for it's display. You can see a complete list of the ````<print>```` optional attributes in 5.9 Tags Appendix. You may also notice that some ````<print>```` tags don't contain quotes around the attribute values when they are contained within another tags attribute, this is because, as of yet, the system can not recognise tags inside other attributes.

````<loop>```` this tells the system that the content contained with in this tag may contain multiple items, and to loop through them.

````<controls>```` these are area's that contain markup which the system may need to completely remove, or process markup within these tags. For e.g., depending on the contentType, the markup within the ````<controls>```` tags in the index.html file, as you can see there are ````<view>````, ````<service>````, ````<inventory>```` tags. As each needs it's own way of handling actions, we've separated each, but still allowed control over how the interactions are displayed.


