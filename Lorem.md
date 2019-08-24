### A list Lorem Ipsum helpers you can use. Try it out!

	irb
	require 'rubygems'
	require 'faker'

### Faker::Lorem

	Faker::Lorem.words(number: 5)
	 => ["accusantium", "ipsa", "et", "exercitationem", "suscipit"]

	Faker::Lorem.word
	 => "neque"

	Faker::Lorem.characters(number: 255)
	 => "j6jr9i6j8vdqjy36p5uhte3j80ia35icmjzgfjnpftkrer0esna8jwrt1papcxb05qxeqi11j22c59yomrxscvs468jf8nm88m5jasqzoyynccchhh671d862jwa1191jeho2cifgsgjl023g387gyctosyp31vwxw2i7s5ofoiur3ypnjsn4je2qne48srtdmshxbrjlbt7j8iqbo1rvus5s3mr81qpc7jovq0za573wnpjy3ojf9538xnelv6"

	Faker::Lorem.sentence(word_count: 10)
	 => "Consequuntur repudiandae sed temporibus sunt ipsam rerum impedit qui tenetur saepe placeat."

	Faker::Lorem.sentences(number: 2)
	 => ["Aperiam et nisi amet libero recusandae aliquid.", "Explicabo consequatur dolores alias dicta."]

	Faker::Lorem.paragraph(sentence_count: 3)
	 => "Delectus qui quae et sunt est velit. Vero aperiam sint. Dicta aut non tempora ipsa nemo porro. Mollitia corrupti voluptas corporis."

	Faker::Lorem.paragraphs(number: 3)
	 => ["Corporis consequatur vitae magnam. Ducimus sequi natus ut molestiae est omnis. Est molestias voluptate alias. Impedit sunt et aliquam a dolor.", "Architecto at similique nesciunt est harum autem iure. Numquam adipisci alias et. Unde deserunt natus laboriosam consequatur at dolorem praesentium. Corporis aspernatur in eius necessitatibus sed ipsa. Aut omnis excepturi repudiandae esse.", "Et quidem animi voluptatem nisi tempora nulla. Quo tenetur blanditiis corporis inventore officia qui qui. Blanditiis quae aut."]