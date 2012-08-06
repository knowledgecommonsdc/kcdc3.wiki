_This is no longer particularly accurate._

  
# Models  
  
We have Sessions, Events, Registrations, and Users:  

	Session (1)----(many) Event (1)----(many) Registration (many)----(1) User  
  
  
## Session  
  
A session is a grouping of Events (classes).  
  
	name # human-readable name for the class  
	start_date = DateField   
	end_date = DateField   
	registration_status (allow, prevent)  # controls whether registration is possible or not  
  
  
## Event  
  
An event is a class or a special event. Usually an Event is associated with many Registrations.  
We’re calling it an Event because “class” would get confusing.  
  
### Site Structure  
	slug = SlugField  # last part of the URL  
	featured = BooleanField  # show on the front page  
### Presentation
	session = ForeignKey(Session)  # which session is this event a part of?  
	title  # regular title of the event  
	short_title  # used when full title won't fit  
	summary = TextField  
	description = TextField  # rich text w image uploads  
	thumbnail = ImageField  
	main_image = ImageField  
### Logistics  
	date = DateTimeField  
	additional_meetings  # additional DateTimeFields for automation (*how*?); details go in the description  
	location_description  # always shown on website  
	location_address1  # shown if location_public is true  
	location_address2  # shown if location_public is true  
	location_city  # always shown on website  
	location_state  # always shown on website  
	location_zip  # always shown on website  
	location_public = boolean  # Should we show full location info? Defaults to true.  
	kcdc_event = boolean  # Is it a KCDC-run event? If not, show disclaimers. Defaults to true.   
	teacher = ManyToManyField(User)  
	facilitator = ManyToManyField(User)  
### Registration
	registration_status (auto, allow, prevent, hide)  
		auto follows the session/week; allow and prevent let admins force opening or closing;   
		hide conceals the registration forms entirely)  
	type ("class","event")  # regular class or special event? we display them differently. Defaults to "class"  
	max_students = IntegerField  
	waitlist_status = Boolean  # is there a waitlist? defaults to true  
	registration = ForeignKey(Registration)  # associates many registration events w this class  
	instructions = TextField  # rich text w image uploads  
	email_instructions = TextField  # students receive this when they register; also shown to registered students on the site  
### Documentation
	writeup = TextField  # rich text w image uploads  
### Administrative
	admin_location_cleared = BooleanField  # for organizer use  
	admin_notes = TextField  # for organizer communication  
	  
> There are several kinds of instructions for each Event:   
> The course page always opens with the "description".  
> Before the class meets, all users see the "instructions".  
> After the class meets, all users see the "writeup" (but can switch back to instructions too).  
  
  
## Registration  
  
A Registration associates a User (student) with an Event (class).  
 
When a student signs up for an event, that creates a Registration object  
 linking the student and the event. If the student cancels, we record a   
 cancellation date but retain the object so that we know how many people   
 cancelled, and when. We can also make notes and mark people absent.  
 
Implementation note: if someone cancels, then rejoins, there will still  
 be a Registration existing for that student. Set date_cancelled to null  
 and update date_registered.  
  
	student = ForeignKey(User)  # which student signed up for the class?  
	date_registered = DateTimeField  # when the person registered  
	student_notes = TextField  # special requests from the student  
	date_cancelled = DateTimeField  # when did the student cancel? defaults to null  
	attended = boolean  # lets teachers/facilitators mark people absent; false means absent; defaults to null  
	admin_notes = TextField  # for organizer communication  
 
  
## User  
  
This data type comes built-in to Django.   
We need to take a closer look.  
  
### Basic fields (probably built in)  
	firstname  
	lastname  
	email = EmailField  
	address1  
	address2  
	city  
	state  
	zip  
	phone  
### Teacher bios:  
	bio = TextArea; can include images  # editable by organizers  
	photo = ImageField  # editable by organizers  
	public_email = BooleanField  # can we show their email on the website? defaults to false    
### Administrative:  
	admin_notes = TextField  # for organizer communication  
  
  
  
Class/calendar admin interface  
==============================  
  
Possibly frontend; possibly frontend and backend.  
  
## Teachers, organizers, and facilitators can:   
- See roster and waitlist  
- Add and remove people to roster  
- Send email to roster and waitlist  
- Record student attendance  
  
## Organizers can also:  
- Edit class information  
- Change class size  
- Add and remove facilitators  
- Add and remove teachers  
